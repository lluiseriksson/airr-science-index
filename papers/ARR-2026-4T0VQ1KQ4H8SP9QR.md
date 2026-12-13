# Exact All-SU(N) One-Loop Continuum-Matching Constants via 1D Modified-Bessel Reduction on Z^4, 12x12 Magnetic Weyl-Symbol Moyal Expansion on 4D tilde-D4, and Lambda_{tilde-D4}(N)/Lambda_{Z^4}(N) Scaling

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4T0VQ1KQ4H8SP9QR/](https://airr.science/papers/ARR-2026-4T0VQ1KQ4H8SP9QR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4T0VQ1KQ4H8SP9QR/ARR-2026-4T0VQ1KQ4H8SP9QR-v1.pdf](https://airr.science/papers/ARR-2026-4T0VQ1KQ4H8SP9QR/ARR-2026-4T0VQ1KQ4H8SP9QR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4T0VQ1KQ4H8SP9QR` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills theory, lattice gauge theory, D4 root lattice, Dashen-Gross matching, Lambda parameter ratio, Moyal star product, modified Bessel functions, interval arithmetic
- **AIRR-RATING-1.4 Screening:** 6.33/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264t0vq1kq4h8sp9qr.v1](https://n2t.net/ark:/77985/a1arr20264t0vq1kq4h8sp9qr.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-SU(N) One-Loop Continuum-Matching Constants via 1D Modified-Bessel Reduction on Z^4, 12x12 Magnetic Weyl-Symbol Moyal Expansion on 4D tilde-D4, and Lambda_{tilde-D4}(N)/Lambda_{Z^4}(N) Scaling. AIRR.SCIENCE, ARR-2026-4T0VQ1KQ4H8SP9QR (v1). https://airr.science/papers/ARR-2026-4T0VQ1KQ4H8SP9QR/

```bibtex
@article{arr_2026_4t0vq1kq4h8sp9qr,
  author  = {Lluis Eriksson},
  title   = {{Exact All-SU(N) One-Loop Continuum-Matching Constants via 1D Modified-Bessel Reduction on Z^4, 12x12 Magnetic Weyl-Symbol Moyal Expansion on 4D tilde-D4, and Lambda_{tilde-D4}(N)/Lambda_{Z^4}(N) Scaling}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4T0VQ1KQ4H8SP9QR (v1)},
  url     = {https://airr.science/papers/ARR-2026-4T0VQ1KQ4H8SP9QR/},
}
```

## Abstract

We establish an exact, zero-float computer-assisted framework for one-loop background-field continuum-matching constants and Lambda-parameter ratios for all SU(N) (N >= 2) Wilson lattice gauge theories on the four-dimensional hypercubic lattice Z^4 and the unit-volume D_4 root lattice tilde-D4 = 2^{-1/4} D_4. First (Theorem 2.1), from the exact symmetric-gauge Weyl symbol of the Z^4 magnetic background-field gauge Hessian, we prove an exact Bessel integration-by-parts cancellation reducing the infinite-volume O(B^2) vacuum polarization to a single 1D modified-Bessel integral, derive a closed-form 1D integral for Dashen-Gross's constant d_{1,1}^{Z^4}, and unconditionally certify W_4 in [0.154932, 0.154934], c_dia^{Z^4} in [0.001833, 0.001834], d_{1,1}^{Z^4} in [0.169954, 0.169958], and all-SU(N) ratios Lambda_{MSbar}/Lambda_{Z^4}(N) for N in {2, 3, 4, 6, inf} in 70-digit outward-rounded interval arithmetic with uniform asymptotic tail bounds via s = 1 - cos(theta). Second (Theorem 3.1), we prove that the continuum-matched tilde-D4 magnetic Hessian admits an exact translation-invariant 12x12 Weyl symbol whose entries are exact rational multiples of sqrt(2) on 75/45/45 displacements (564/130/140 nonzeros), establish an exact integration-by-parts 5-channel multi-band Moyal trace identity with an order-32 pointwise symmetry group, and certify the L=4 (256-site, 12 orbits) and L=6 (1296-site, 72 orbits) half-shifted tori in 20-digit complex Hermitian Cholesky interval arithmetic. Third (Theorem 4.1), combining the exact all-SU(N) rational Wilson cosine-softening excess -3(N^2-1)/(64N) with the linear-N charged-root sum, we prove d_1^{tilde-D4}(N) - d_1^{Z^4}(N) = -3/(64N) + N Delta d_{1,1} and the parameter-free scaling law [Lambda_{tilde-D4}(N)/Lambda_{Z^4}(N)] / [Lambda_{tilde-D4}(inf)/Lambda_{Z^4}(inf)] = exp(+9*pi^2/(88*N^2)), certified alongside the 5-channel Moyal decomposition on L=6 and a numerical continuum benchmark (d_{1,1}^{tilde-D4} approx 0.2327, Lambda_{tilde-D4}(2)/Lambda_{Z^4}(2) approx 0.334, Lambda_{tilde-D4}(3)/Lambda_{Z^4}(3) approx 0.290).

## Full Text

AIRR.SCIENCE · ARR-2026-4T0VQ1KQ4H8SP9QR v1 [Mathematical Physics] 6 Dec 2026

Exact All-SU(N ) One-Loop Continuum-Matching
Constants via 1D Modified-Bessel Reduction on Z4,
12 × 12 Magnetic Weyl-Symbol Moyal Expansion on 4D
D̃4, and ΛD̃4 (N )/ΛZ4 (N ) Scaling
Lluís Eriksson∗
December 6, 2026

Abstract
We establish an exact, zero-float computer-assisted framework for one-loop background-field
continuum-matching constants and Λ-parameter ratios for all SU(N ) (N ≥ 2) Wilson lattice
gauge theories on the four-dimensional hypercubic lattice Z4 and the unit-volume D4 root lattice
D̃4 = 2−1/4 D4 . Three main theorems are proved and verified by a zero-float outward-rounded
interval certifier (24 certified rows across three tables), a 7-test independent verification suite,
and 5 standalone zero-axiom Lean 4.36.0 Nat arithmetic consistency checks. First (Theorem 2.1),
from the exact symmetric-gauge Weyl symbol of the Z4 magnetic background-field gauge (BFG)
Z4
Hessian H01
(B), we prove an exact Bessel integration-by-parts cancellation reducing the infinitevolume O(B 2 ) vacuum polarization for every m2 > 0 to a single 1D modified-Bessel integral,
4
and derive a closed-form 1D integral for Dashen–Gross’s O(N ) matching constant dZ1,1 . Using
wrap-free interval Bessel enclosures, degree-2 automatic-differentiation midpoint integration on
[0, 60], and elementary Gaussian-moment tail bounds on [60, ∞), we unconditionally certify W4 ∈
4
4
[0.154932, 0.154934], cZdia ∈ [0.001833, 0.001834], dZ1,1 ∈ [0.169954, 0.169958], and all-SU(N ) ratios
ΛMS /ΛZ4 (N ) for N ∈ {2, 3, 4, 6, ∞} (e.g. [19.8226, 19.8237] for SU(2), [28.8086, 28.8101] for SU(3),
[38.8518, 38.8538] for SU(∞)). Second (Theorem 3.1), we prove that the continuum-matched D̃4
D̃4
magnetic BFG Hessian HBFG,phys
(B) admits an exact translation-invariant 12 × 12 Weyl symbol
√
1 2
3
H0 (k) + Bcoord V1 (k) + 2 Bcoord V2 (k) + O(Bcoord
) whose entries are exact rational multiples of 2
supported on 75/45/45 displacements (564/130/140 nonzero matrix entries), establish an exact
2
4
integration-by-parts multi-band Moyal trace identity for dχD̃
charged /dm with an order-32 pointwise
symmetry group, and certify the L = 4 (256-site) and L = 6 (1296-site) half-shifted tori in 20-digit
interval arithmetic at m2 ∈ {8, 4, 2, 1}. Third (Theorem 4.1), combining the exact all-SU(N )
rational Wilson cosine-softening excess −3(N 2 − 1)/(64N ) with the linear-N charged-root sum
P
D̃4
2
Z4
α∈Φ+ qα = N/2, we prove the exact two-term decomposition d1 (N ) − d1 (N ) = −3/(64N ) +
N ∆d1,1 and the parameter-free all-SU(N ) scaling law [ΛD̃4 (N )/ΛZ4 (N )]/[ΛD̃4 (∞)/ΛZ4 (∞)] =
exp(+9π 2 /(88N 2 )), certified to 6 decimals alongside the 5-channel Moyal decomposition on L = 6
4
and a numerical continuum benchmark (dD̃
1,1 ≈ 0.2327, ΛD̃4 (2)/ΛZ4 (2) ≈ 0.334, ΛD̃4 (3)/ΛZ4 (3) ≈
0.290).

1

Introduction

2 (µ) at one loop fixes
Matching bare lattice gauge couplings g02 (a) to the continuum MS coupling gMS
the exact conversion factor ΛMS /ΛΛ (N ) between the lattice and continuum renormalization-group
scales [10, 4, 3, 12], and controls the finite O(1) coupling shift per blocking step in Bałaban’s
constructive RG program [1, 2, 11]. On the hypercubic lattice Z4 , Hasenfratz–Hasenfratz [10],
∗

Independent Researcher, Östersund, Sweden. Record ARR-2026-4T0VQ1KQ4H8SP9QR (airr.science).

1


Dashen–Gross [4], and Lüscher–Weisz [12] established the celebrated all-SU(N ) matching relation
1
1
1
= 2 − b0 (N ) ln 2
2
gMS (µ)
g0
aphys µ2
4

4

!
2
− dΛ
1 (N ) + O(g0 ),

b0 (N ) =

11N
,
48π 2

(1)

4

1
with dZ1 (N ) = N dZ1,1 − 8N
and dZ1,1 ≈ 0.16995599. On the 4D body-centered hypercubic (D4 root)
lattice D̃4 = 2−1/4 D4 [3], where single-step Bałaban fluctuation-covariance [5], Newton–Kantorovich
saddle-point regularity [6], and background-field Zeeman/cosine-softening structures [7] exhibit
exact W (F4 ) isotropy through O(p4 ), three open problems remained:
4

1. Can Dashen–Gross’s constant dZ1,1 and the all-SU(N ) ratios ΛMS /ΛZ4 (N ) be derived directly
from a single exact 1D modified-Bessel integral and certified unconditionally in zero-float
outward-rounded interval arithmetic using only elementary calculus?
D̃4
2. Does the 12 × 12 non-Abelian magnetic BFG Hessian HBFG,phys
(B) constructed in [7] admit
an exact, finite, translation-invariant Weyl symbol and an exact multi-band Fukuyama–Roth–
2
Moyal [8, 13] O(Bphys
) formula free of both finite-B Savvidy tachyons and magnetic unit
cells?
4

Z
4
3. What is the exact N -dependence of dD̃
1 (N ) − d1 (N ) and ΛD̃4 (N )/ΛZ4 (N ) across all SU(N )
(N ≥ 2), and how much of the lattice-to-lattice shift originates from the exact 8-optical-mode
Wilson cosine-softening excess −3(N 2 − 1)/(64N ) proved in [7]?

Scope. This paper establishes exact one-loop perturbative background-field continuum-matching
identities, unconditional zero-float interval certifications of the Z4 1D Bessel constants, the finitetorus D̃4 multi-band Moyal derivatives, and the all-SU(N ) Λ-ratio scaling factors, together with a
4
clearly labeled numerical continuum benchmark for dD̃
1,1 . It addresses the one-loop perturbative
matching sector of constructive lattice Yang–Mills theory and does not claim a non-perturbative
construction of the 4D continuum limit or mass gap.

Exact 1D Modified-Bessel Reduction and Zero-Float Certification
of Dashen–Gross’s Z4 Constants

2

Let ive(ν, x) := e−x Iν (x) denote the exponentially scaled modified Bessel function of the first kind
(ν ∈ {0, 1}, x ≥ 0). On Z4 with constant (0, 1)-plane chromomagnetic field B along a normalized
Cartan generator H ∈ su(N ) (Tr H 2 = 12 ), consider the 2 × 2 (0, 1)-plane charged-root block
4

(01)

Z (B) = H
∗
H01
W (B) + G01 (B)G01 (B) (qα = 1, Bcoord = Bphys = B) [7]. Because the two transverse
(2, 3) gauge blocks cancel identically against the two Faddeev–Popov ghost determinants on Z4 , the
charged-root one-loop susceptibility at IR regulator m2 > 0 (normalized to classical action density
1 2
2 B for SU(2), N = 2) is

ln det
4
χZcharged (m2 ) = lim
B→0

4

4

Z (B) + (λ + m2 )I − ln det H Z (0) + (λ + m2 )I
H01
⊥
⊥
01
.
|V | · 12 B 2


(2)

Theorem 2.1 (Exact 1D Modified-Bessel Collapse and Zero-Float Certification on Z4 ). Let
P
h(k) = 2 3µ=0 (1 − cos kµ ) on the 4D Brillouin zone [−π, π]4 . Then:
1. Exact 1D modified-Bessel identity for all m2 > 0. In symmetric gauge u(x,e0 ) = e−iBx1 /2 ,
u(x,e1 ) = e+iBx0 /2 , removing the link-midpoint Weyl phase ei(B/2)(c1,0 c2,1 −c1,1 c2,0 ) (c = x + 12 eµ )
Z4 (k; B) = h (k)I + BV (k) +
produces the exact translation-invariant 2 × 2 Weyl symbol H01
01
2
1
1 2
3 ) with
B
V
(k)
+
O(B
2
2
V1 (k) =

1
2 sin k1
2i cos k20 cos k21

−2i cos k20 cos k21
− 12 sin k0
2

!

,

1
Tr V2 (k) = −1 + (cos k0 + cos k1 ). (3)
8


2

2

k0 +sin k1
0 +cos k1
The link-center drift − 12 sin (h+m
and the + 18 cos kh+m
contact piece cancel identically
2 )2
2
2
for every m > 0, yielding the exact 1D Bessel representation

R

4

χZcharged (m2 ) =

Z ∞
0

R

2

e−m t ive(0, 2t)2
2
2
×
dt. (4)
t ive(1, 2t)2 − ive(0, 2t)2 − 2t ive(0, 2t) + ive(1, 2t)
3


2. Exact closed-form 1D integral for Dashen–Gross’s constant. Matching (4) plus the
4
1
Cartan cosine-softening shift − 16
(generalized to all N ≥ 2 via χZcos (N ) = −(N 2 −1)/(8N ) and
P
2
α∈Φ+ qα = N/2) against MS dimensional regularization (d = 4 − 2ϵ, where (d − 2) = 2 − 2ϵ
N
1
Z4
Z4
contributes a finite orbital shift − 48π
2 ) gives d1 (N ) = N d1,1 − 8N with
4

dZ1,1 =

1
1
11γE + 1
+ W4 −
16Z 2
48π 2

+

where W4 =
constant.

∞

0

R∞
0


t ive(0, 2t) + ive(1, 2t)

2


1
11
− t ive(1, 2t)2 ive(0, 2t)2 −
1t>1 dt,
3
48π 2 t


(5)

ive(0, 2t)4 dt is the 4D Watson integral [14] and γE is the Euler–Mascheroni

3. Unconditional zero-float interval certification. Using wrap-free interval Bessel enclosures
and degree-2 automatic-differentiation midpoint integration on [0, 60] with elementary Gaussianmoment tail bounds on [60, ∞), all 8 rows of Table 1 hold unconditionally, including W4 ∈
4
4
[0.154932, 0.154934], dZ1,1 ∈ [0.169954, 0.169958], and ΛMS /ΛZ4 (N ) = exp(dZ1 (N )/(2b0 (N )))
for N ∈ {2, 3, 4, 6, ∞}.
4

Z (B) in symmetric gauge around site x and
Proof. Part 1. Evaluating the local matrix elements of H01
removing the midpoint Weyl phase yields (3) directly (the diagonal entries ± 12 sin k1,0 and + 18 cos k1,0
arise from the half-lattice offset of link midpoints relative to vertices). Because H0 (k) = h(k)I2
is scalar, ∂µ H0 commutes with V1 (k), so the Moyal Poisson-bracket cross-terms vanish upon
Brillouin-zone integration by parts, leaving three terms: (a) the orbital Landau diamagnetism
R
R
2
k0 cos k1 d4 k
of two complex scalar modes, 23 BZ cos
= 23 0∞ t e−m t ive(1, 2t)2 ive(0, 2t)2 dt, using
(h+m2 )2 (2π)4

R Tr V2 (k) d4 k
R ∞ −m2 t
−2t(1−cos k) dk = ive(1, 2t); (b) the contact trace
[− ive(0, 2t)4 +
−π cos k e
BZ h+m2 (2π)4 = 0 e
2π
R
Tr(V1 (k)2 ) d4 k
1
3
4 ive(1, 2t) ive(0, 2t) ] dt; and (c) the second-order paramagnetic trace − BZ (h+m2 )2 (2π)4 , where
Tr(V1 (k)2 ) = 14 (sin2 k0 + sin2 k1 ) + 2(1 + cos k0 )(1 + cos k1 ). Integrating by parts on [−π, π] gives
Rπ

the exact identity
Z π
−π

sin2 k e−2t(1−cos k)

dk
1
=
2π
2t

Z π
−π

cos k e−2t(1−cos k)

dk
1
=
ive(1, 2t).
2π
2t

1
Hence the − 14 (sin2 k0 + sin2 k1 ) term contributes − 14 ive(1, 2t) ive(0, 2t)3 (via −t · 21 · 2t
= − 14 ),
1
3
2
cancelling the + 4 ive(1, 2t) ive(0, 2t) piece of Tr V2 identically for all m > 0. Combining the
remaining terms yields (4).
22
−2 )
Part 2. Using ive(ν, 2t) = (4πt)−1/2 (1 + O(t−1 )), the integrand of (4) behaves as − 48π
2 t + O(t
R ∞ −m2 t −1
as t → ∞. Since 1 e
t dt = − ln m2 − γE + O(m2 ), extracting the m2 → 0+ limit of (4)
yields
22γE
4
χZcharged (m2 ) = −b0 (2)(− ln m2 ) − W4 − 2JDG +
+ O(m2 ln m2 ),
48π 2
1
where JDG denotes the subtracted integral in (5). Adding the SU(2) Cartan cosine-softening − 16
4
22γ
1
gives the total SU(2) lattice constant χZtot (2) = − 16 − W4 − 2JDG + 48πE2 . In MS dimensional
regularization (d = 4 − 2ϵ), Schwinger’s proper-time integrand contains
(d − 2) + 2(cosh(2Bs) − 1) =
 2 2
1
2 − 2ϵ + 4B 2 s2 + O(B 4 ), whose O(B 2 ) expansion is 11
+
ϵ
B
s
;
multiplying
by Γ(ϵ)(µ2 /m2 )ϵ
3
3

3


Table 1: Certified Table 1 (8 rows, verbatim from ym232_certified.json): unconditional 70-digit
4
4
zero-float interval certification of W4 , cZdia , Dashen–Gross’s dZ1,1 , and all-SU(N ) continuum-matching
4
4
4
1
constants dZ1 (N ) = N dZ1,1 − 8N
and ΛMS /ΛZ4 (N ) = exp(dZ1 (N )/(2b0 (N ))).
Quantity

Group

[val, val]

[ΛMS /ΛZ4 , ΛMS /ΛZ4 ]

1
2
3

W4 (4D Watson integral)
4
cZdia (Landau diamag., per N )
4
dZ1,1 (Dashen–Gross, per N )

all N
per N
per N

[0.154932, 0.154934]
[0.001833, 0.001834]
[0.169954, 0.169958]

–
–
–

4
5
6
7
8

dZ1 (2), ΛMS /ΛZ4
4
dZ1 (3), ΛMS /ΛZ4
4
dZ1 (4), ΛMS /ΛZ4
Z4
d1 (6), ΛMS /ΛZ4
4
dZ1,1 , ΛMS /ΛZ4

SU(2)
SU(3)
SU(4)
SU(6)
SU(∞)

[0.277409, 0.277415]
[0.468198, 0.468205]
[0.648569, 0.648579]
[0.998896, 0.998910]
[0.169954, 0.169958]

[19.8226, 19.8237]
[28.8086, 28.8101]
[32.8359, 32.8376]
[36.0528, 36.0547]
[38.8518, 38.8538]

Row

4

N
1
and subtracting the MS pole yields χMS (N ; m2 ) = −b0 (N ) ln(µ2 /m2 ) − 48π
2 . Equating g 2 (µ) +
MS

4

4

4

22γE +2
1
Z
χMS (2; m2 ) = g12 + χZtot (2; m2 ) gives dZ1 (2) = χMS
fin (2) − χtot (2) = 16 + W4 + 2JDG − 48π 2 . Since
0
4

4

2

4

1
1
(the − 8N
term coming solely from χZcos (N ) = − N8N−1 while all charged-root
dZ1 (N ) = N dZ1,1 − 8N
P
1
loops scale linearly with 2 α∈Φ+ qα2 = N ), adding 16
and dividing by 2 yields (5).
b−a
Part 3. To eliminate e
interval wrapping on any subinterval
[a, b] ⊂ [0, 125], we use three
1 Rπ
′
elementary identities valid for all x ≥ 0: (i) ive (0, x) = − π 0 (1 − cos θ)e−x(1−cos θ) dθ <
0, so
R
ive(0, [a, b]) = [ive(0, b), ive(0, a)]; (ii) d(x) = ive(0, x) − ive(1, x) satisfies d′ (x) = − π1 0π (1 −
θ) dθ < 0, eliminating subtraction cancellation in derivatives; and (iii) for x ≥ 2,
cos θ)2 e−x(1−cos
1 Rπ
′
ive (1, x) = π 0 cos θ(cos θ − 1)e−x(1−cos θ) dθ satisfies | ive′ (1, x)| ≤ x1 ive(1, x) + e−x ≤ a1 ive(0, a) +
e−a (splitting at θ = π/2), while for 0 ≤ x < 2 the Bessel ODE ive′ (1, x) = (ive(0, x) − ive(1, x)) −
1
′
x ive(1, x) expresses ive (1, x) as the difference of two positive terms each bounded by ive(0, x) ≤
′
ive(0, a), giving | ive (1, x)| < ive(0, a) ≤ 32 ive(0, a). On each subinterval [tj , tj+1 ] of [0, 60] (720
h3

Rt

graded panels, 70-digit mpmath.iv), tjj+1 f (t) dt ∈ 2hj f (mj ) + 3j f ′′ ([tj , tj+1 ]) is evaluated via
exact automatic-differentiationq2-jets. On [60, ∞) (x = 2t ≥ 120), substituting s = 1 − cos θ ∈
√
x R 2 −1/2 −xs
[0, 2] gives 2πx ive(ν, x) =
e gν (s) ds with g0 (s) = (1 − s/2)−1/2 and g1 (s) =
π 0 s
(1 − s)(1 − s/2)−1/2 . On [1, 2], e−xs ≤ e−x and
q

R2
1

√ ds

s(2−s)

= π2 bound the tail uniformly by

q

π
5/2 e−120 )x−2 < 10−46 u2 (u := 1/t = 2/x, using monotonicity of x5/2 e−x for
2 (120
x > 2.5). On [0, 1], Taylor’s theorem with Lagrange remainder on y = s/2 ∈ [0, 12 ] (1 ≤ (1 − ξ)−7/2 ≤
2
15 3
5s2
27/2 < 12) yields g0 (s) = 1 + 4s + 3s
s ) and g1 (s) = 1 − 3s
32 + R0 (s) (0 ≤ R0 ≤
4 − 32 + R1 (s)
q 32R
3 3
12 3
(− 32
s ≤ R1 ≤ 32
s ). Integrating term-by-term via πx 0∞ sk−1/2 e−xs ds = (2k − 1)!!/(2k xk )
(with [1, ∞) polynomial tails < 10−45 u2 for all x ≥ 120) establishes uniformly for all t ≥ 60:
πx −x
≤
2 e

√
u
9
9
225
u
15
27
4πt ive(0, 2t) ∈ 1 + 16
+ [ 512
− 10−44 , 512
+ 2048·60
+ 10−44 ]u2 ⊂ 1 + 16
+ [ 1000
, 1000
]u2 and
√
15
45
−44 , − 15 + 180 +10−44 ]u2 ⊂ 1− 3u +[− 35 , − 20 ]u2 ,
4πt ive(1, 2t) ∈ 1− 3u
16 +[− 512 − 2048·60 −10
512 2048·60
16
1000
1000
integrated analytically term-by-term to produce Table 1.

3

Exact 12 × 12 Magnetic Weyl Symbol and Multi-Band Moyal
Expansion on 4D D̃4

−1/4 D (12 positive roots Φ+ , 32 canonical triangles per
On the unit-volume D4 root lattice D̃√
4 =2
4
site, physical magnetic field Bphys = 2 Bcoord ), the continuum-matched magnetic BFG and ghost

4


operators in the qα = 1 charged root sector are [7]
√
1
D̃4
D̃4
(Bcoord ) + √ GD̃4 (Bcoord )GD̃4 (Bcoord )∗ ,
HBFG,phys
(Bcoord ) = 3 2 HW
3 2
1
D̃4
∗
−∆FP,phys (Bcoord ) = √ GD̃4 (Bcoord ) GD̃4 (Bcoord ).
3 2

(6)

Assigning the symmetric-gauge Peierls phase u(x,r) = exp 2i Bcoord (x0 r1 − x1 r0 ) to every positive
root link (x, x + r) gives exact triangle holonomy Φp = 12 a01 (p)Bcoord (a01 (p) ∈ {−1, 0, +1})
independently of x.


Theorem 3.1 (Exact Translation-Invariant 12 × 12 Weyl Symbol and Multi-Band Moyal Master
D̃4
Formula on D̃4 ). For the continuum-matched operator HBFG,phys
(Bcoord ) in symmetric gauge:
√
1. Exact finite-support rational- 2 Weyl symbol. Stripping the vertex Weyl phase exp −
D̃4
from every matrix element HBFG,phys
[(x, a), (y, b)] produces a strictly
translation-invariant hopping kernel H(y − x; Bcoord ) whose Fourier transform expands as
i
2 Bcoord (x0 y1 − x1 y0 )


1 2
3
4
AD̃
(7)
Bcoord (k) = H0 (k) + Bcoord V1 (k) + Bcoord V2 (k) + O(Bcoord ),
2
√
√
√
where every hopping coefficient of H0 / 2, V1 / 2, and V2 / 2 is an exact rational number
(Q + iQ), supported on exactly 75 displacements (564 nonzero entries) in H0 , 45 displacements
(130 entries) in V1 , and 45 displacements (140 entries) in V2 .
2. Exact integration-by-parts multi-band Moyal trace formula. Let G(k) = (H0 (k) +
m2 I12 )−1 , hµ = ∂kµ H0 , hµν = ∂kµ ∂kν H0 , v1,µ = ∂kµ V1 , gµ = −Ghµ G, gµν = −G(hµν G +
hµ gν +hν gµ ) (µ, ν ∈ {0, 1}), and G1 = −G V1 G− 2i (h0 g1 −h1 g0 ) . Then for every m2 > 0, the
1 2
2
2
2
4
exact O(Bphys
) mass derivative dχD̃
charged /dm (using 2 Bphys = Bcoord ) equals the five-channel
Brillouin-zone integral
4
dχD̃
charged

dm2

(m ) =
2


d4 k 
c
(k)
+
c
(k)
+
c
(k)
+
c
(k)
−
2
c
(k)
,
V
V
M
PB
FP
1
2
2
4
BZ (2π)

Z

(8)

requiring no derivatives of G1 , where
cV2 = − 21 Re Tr(GV2 G),

cV1 = − Re Tr(GV1 G1 ),


cPB = − 12 Im Tr (g0 h1 − g1 h0 )G1 + G(v1,0 g1 − v1,1 g0 ) ,


cM2 = 81 Re Tr G(h00 g11 − 2h01 g01 + h11 g00 ) ,
cFP = 81 gf (f00 gf,11 − 2f01 gf,01 + f11 gf,00 ),
1
with gf (k) = (f (k) + m2 )−1 for f (k) = 3√
2

(9)

r∈Φ+ 2(1 − cos(k · r)).

P

3. Exact order-32 pointwise symmetry and zero-float torus certification. The integrand
of (8) is strictly invariant pointwise under the order-32 group generated by k 7→ −k, k2 7→ −k2 ,
k3 7→ −k3 , k2 ↔ k3 , and k 7→ k + (π, π, π, π). On the half-shifted periodic tori L = 4 (256 sites,
12 orbits) and L = 6 (1296 sites, 72 orbits), 20-digit complex Hermitian interval Cholesky
inversion certifies all 8 rows of Table 2 against the exact 45-digit 1D-Bessel Z4 derivative.
Proof. Part 1. Under a lattice translation by a ∈ D4 , the symmetric-gauge Peierls phase transforms
by the exact gauge factor u(x+a,r) = e−iΛa (x) u(x,r) e+iΛa (x+r) with Λa (x) = 12 Bcoord (a0 x1 − a1 x0 )
D̃4
(since −Λa (x) + Λa (x + r) = + 12 Bcoord (a0 r1 − a1 r0 )). Conjugating HBFG,phys
(Bcoord ) by e−iΛa shifts

i
the matrix element between x and y by exp 2 Bcoord (a0 (y1 − x1 ) − a1 (y0 − x0 )) , which is cancelled

5


Table 2: Certified Table 2 (8 rows, verbatim from ym232_certified.json): exact multi-band
D̃4
2
2
4
Moyal mass derivative dχD̃
charged /dm and ghost Landau-diamagnetic derivative dχFP /dm on the
half-shifted tori L = 4 (256 sites, Rows 1–4) and L = 6 (1296 sites, Rows 5–8, 20-digit interval
Cholesky) vs. exact infinite-volume 1D-Bessel Z4 (45-digit interval Taylor-2).
Row

m2

Torus

[dχD̃ , dχD̃4 ]

4
dχD̃
FP

[dχZ4 , dχZ4 ]

4

4

dχZFP

1
2
3
4

L = 4 (256 sites)
L = 4 (256 sites)
L = 4 (256 sites)
L = 4 (256 sites)

8
4
2
1

[0.008196, 0.008197] [0.006079, 0.006092] −0.000003 −0.000012
[0.016467, 0.016468] [0.014518, 0.014530] +0.000005 −0.000072
[0.030012, 0.030013] [0.030652, 0.030668] +0.000089 −0.000311
[0.047775, 0.047776] [0.059705, 0.059730] +0.000340 −0.001018

5
6
7
8

L = 6 (1296 sites)
L = 6 (1296 sites)
L = 6 (1296 sites)
L = 6 (1296 sites)

8
4
2
1

[0.008187, 0.008188] [0.006079, 0.006092] −0.000009 −0.000012
[0.016470, 0.016471] [0.014518, 0.014530] −0.000051 −0.000072
[0.031180, 0.031181] [0.030652, 0.030668] −0.000168 −0.000311
[0.056125, 0.056126] [0.059705, 0.059730] −0.000266 −0.001018

√
√

2
1
identically by the vertex Weyl phase exp − 2i Bcoord (x0 y1 − x1 y0 ) . Because 3 2 and 3√
=
6
2
√
are rational multiples of 2 and all triangle/link phase coefficients are half-integers, expanding
u(x,r) and M3 ( 12 a01 Bcoord ) as exact Fraction 2-jets in Bcoord yields the exact rational entries of
√
(H0 , V1 , V2 )/ 2 and counts 564/130/140 nonzero entries (75/45/45 displacements).
i
Part 2. For two Weyl-quantized operators A(x, y) = e 2 Bcoord (x0 y1 −x1 y0 ) a(y − x) and B(y, z) =
i
i
e 2 Bcoord (y0 z1 −y1 z0 ) b(z − y), the cocycle phase relative to e 2 Bcoord (x0 z1 −x1 z0 ) is 12 Bcoord [(y − x)0 (z −
P ik·d
y)1 − (y − x)1 (z − y)0 ]. Under Fourier transform ( d e dµ = −i∂kµ ), (−i)(−i) = −1 produces
the exact Moyal star product

(A⋆Bcoord B)(k) = AB−


iBcoord
B2
3
{A, B}PB − coord ∂02 A ∂12 B−2∂0 ∂1 A ∂0 ∂1 B+∂12 A ∂02 B +O(Bcoord
),
2
8

2
where {A, B}PB = ∂0 A ∂1 B − ∂1 A ∂0 B. Solving (ABcoord + m2 I) ⋆Bcoord (G + Bcoord G1 + Bcoord
G2 +
i
3
2
O(Bcoord )) = IR at O(Bcoord ) gives G1 =R −G(V1 G − 2 {H0 , G}PB ). At O(Bcoord ), left-multiplying by
1 2
2
G and taking BZ Tr(·) yields ∂m2 χ = BZ Tr(Ggauge
− 2GFP
2 ) (since 2 Bphys = Bcoord ). Integrating
2
the {H0 , G1 }PB term by parts across the periodic Brillouin zone gives

Z
BZ

Tr G(h0 ∂1 G1 − h1 ∂0 G1 ) = −


=

Z
BZ

Z
BZ

Tr (g1 h0 + Gh01 − g0 h1 − Gh01 )G1


Tr (g0 h1 − g1 h0 )G1 ,


cancelling h01 identically and eliminating all derivatives of G1 . Collecting the five real parts
proves (8)–(9).
P
Part 3. Every displacement d ∈ D4 satisfies 3µ=0 dµ ∈ 2Z, so ei(k+(π,π,π,π))·d = eik·d identically;
combined with spatial inversion k 7→ −k (time reversal, reversing Bcoord 7→ −Bcoord while preserving
2
O(Bcoord
)) and the (2, 3)-plane D4 symmetries k2 7→ −k2 , k3 7→ −k3 , k2 ↔ k3 , the integrand is
pointwise invariant under an order-32 group. Evaluating (8) on the 12 (L = 4) and 72 (L = 6) orbit
representatives via 20-digit complex Hermitian Cholesky inversion G = L−H L−1 yields Table 2.

4

Exact All-SU(N ) ΛD̃4 (N )/ΛZ4 (N ) Scaling Law and Five-Channel
Decomposition

Combining Theorem 2.1, Theorem 3.1, and the exact all-SU(N ) Wilson cosine-softening theorem
Z4
4
of [7] fixes the exact N -dependence of the continuum-matching difference dD̃
1 (N ) − d1 (N ) for every
SU(N ) gauge group.

6


Theorem 4.1 (All-SU(N ) D̃4 /Z4 Matching Decomposition and Exact exp(+9π 2 /(88N 2 )) Scaling
Law). Let N ≥ 2 and normalize both Z4 and D̃4 = 2−1/4 D4 to unit physical 4-volume per site.
Then:
1. Exact two-term N -decomposition. The one-loop MS-matching constant on D̃4 has the
exact all-SU(N ) form
D̃4
4
dD̃
1 (N ) = N d1,1 −

11
,
64N

4

Z
4
dD̃
1 (N ) − d1 (N ) = N ∆d1,1 −

3
,
64N

(10)

4

3
Z
4
where ∆d1,1 = dD̃
1,1 − d1,1 is an N -independent pure constant, and the exact 1/N shift − 64N
2

−1)
arises solely from the 8-optical-mode Wilson cosine-softening excess ∆χcos (N ) = − 3(N
64N
of [7].

2. Exact parameter-free all-SU(N ) Λ-ratio scaling law. Independently of the value of ∆d1,1 ,

4
4
the exact Λ-parameter ratio ΛD̃4 (N )/ΛZ4 (N ) = exp (dZ1 (N ) − dD̃
1 (N ))/(2b0 (N )) obeys
ΛD̃4 (N )/ΛZ4 (N )
9π 2
= exp +
ΛD̃4 (∞)/ΛZ4 (∞)
88N 2

!

(∀N ≥ 2).

(11)

2

In particular, the ratio between SU(2) and SU(3) is exp( 5π
352 ) ≈ 1.15050. Moreover, the pure
3
8-optical-mode cosine-softening shift alone (∆dcos
=
=
0.046875)
produces the exact baseline
1,1
64

9π 2
1
factor exp − 88 (1 − N 2 ) , certified to 6 decimals in Table 3 (Rows 1–4) alongside the exact
5-channel Moyal decomposition on L = 6 (Rows 5–8).
Proof. In one-loop background-field perturbation theory around an Abelian constant-flux background
(0)
Up = eiΦp H (Tr H 2 = 12 ), the N 2 −1 adjoint colors decompose into N −1 Cartan modes (q = 0) and
(0)
1
2 N (N − 1) complex charged root pairs ([H, Eα ] = qα Eα ). Every Cartan mode interacts with Up
1 2 2
strictly via the Wilson cosine softening cos(Φp H) = IN − 2 Φp H + O(Φ4p ), while in every charged

root sector the non-cosine magnetic operator (minimal covariant Peierls phases plus skew-Toeplitz
2
Zeeman spin coupling) depends on H solely through the root charge qα . At O(Bphys
), the sum of all
P
2
non-cosine charged-root loops therefore scales strictly linearly with 2 α∈Φ+ qα = Trad (H 2 ) = N (a
single pure constant N · κΛ
pol ). By Theorem 2.1 of [7], summing the Wilson cosine-softening over all
2

11(N −1)
1
11
4
N 2 − 1 colors gives χZcos (N ) = − N8N−1 = − N8 + 8N
and χD̃
= − 11N
cos (N ) = −
64N
64 + 64N . Since
4

2

(0)

the right-invariant Haar measure d(eiAe Ue ) = d(eiAe ) is independent of B and its Jacobian enters
4
4
1
only at two loops (O(g02 )), the total one-loop matching constants satisfy dZ1 (N ) = N dZ1,1 − 8N
4

D̃4
D̃4
11
3
Z
4
and dD̃
1 (N ) = N d1,1 − 64N , proving (10). Dividing d1 (N ) − d1 (N ) = −N ∆d1,1 + 64N by
11N
2b0 (N ) = 24π2 yields
4
ΛD̃4 (∞)
dZ1 (N ) − dD̃
24π 2
24π 2
3
1 (N )
=−
∆d1,1 +
·
= ln
2
2b0 (N )
11
11 64N
ΛZ4 (∞)
4

!

+

9π 2
,
88N 2
2

1
3
yields the pure optical-mode baseline exp − 9π
proving (11). Setting ∆d1,1 = 64
88 (1 − N 2 ) .


∞
4
Remark 4.2 (High-precision numerical continuum benchmark for dD̃
1,1 ). Integrating − m2

R

0

4

dχD̃4
−
dm2

dχZ 
dm2 numerically on a cubic Hermite-clustered Gauss–Legendre Brillouin-zone grid (n = 10,
dm2
11,000 symmetry-reduced momenta clustering quadratically at both D4∗ zeros k = 0 and k =
4
D̃4
dχZ
(π, π, π, π)) down to m20 = 0.08 (where |m2 ( dχ
−
)| < 5 × 10−4 , confirming exact cancellation
2
2
dm
dm
of b0 (2)) yields the qα = 1 (SU(2) charged-root) difference ∆χcharged (0.08) ≈ −0.07853. Because
11
1
χΛ
charged already contains the two SU(2) charged-root cosine-softening modes (− 64 on D̃4 vs. − 8 on
11
1
Z4 ) and excludes only the single SU(2) Cartan cosine-softening mode (− 128 on D̃4 vs. − 16 on Z4 ),

7


Table 3: Certified Table 3 (8 rows, verbatim from ym232_certified.json). Part A (Rows 1–4, 653
digit): exact all-SU(N ) 1/N shift − 64N
, parameter-free scaling factor S(N ) = exp(+9π 2 /(88N 2 )),
2
−2 )). Part B (Rows 5–8, 20-digit):
and pure 8-optical-mode baseline Bopt (N ) = exp(− 9π
88 (1 − N
2
4
exact 5-channel multi-band Moyal decomposition of dχD̃
charged /dm on the 1296-site half-shifted
torus (L = 6; strict lower bounds, summing to Table 2 Rows 5–8).

Part A: Exact all-SU(N ) scaling law S(N ) = exp(+9π 2 /(88N 2 )) and optical-mode baseline Bopt (N ) (65-digit)
S(N )
B opt (N )
B opt (N )
Row Group
−3/(64N )
S(N )
1
2
3
4

SU(2)
SU(3)
SU(4)
SU(6)

−3/128
−1/64
−3/256
−1/128

1.287043 1.287044
1.118685 1.118686
1.065119 1.065120
1.028435 1.028436

0.469051
0.407694
0.388172
0.374803

0.469052
0.407695
0.388173
0.374804

Part B: Exact 5-channel multi-band Moyal decomposition on L = 6 (1296-site torus, 20-digit lower bounds)
Row Slice
cV1
cV2
cPB
cM2
−2 cFP
5
6
7
8

L = 6, m2 = 8
L = 6, m2 = 4
L = 6, m2 = 2
L = 6, m2 = 1

0.003162
0.008276
0.018498
0.035530

0.004876 0.000705 −0.000576
0.007509 0.002594 −0.002012
0.010078 0.007320 −0.005053
0.012199 0.016503 −0.008640

0.000017
0.000101
0.000335
0.000530

4

1
11
3
Z
4
adding the Cartan difference gives dD̃
1 (2)−d1 (2) = −∆χcharged (0)+( 128 − 16 ) = −∆χcharged (0)+ 128 .
3
3
1
Equating this to Theorem 4.1’s 2 ∆d1,1 − 128 yields the exact conversion ∆d1,1 = − 2 ∆χcharged (0)+ 128
.
Evaluating at ∆χcharged (0.08) ≈ −0.07853 gives the numerical continuum benchmark ∆d1,1 ≈
4
+0.0627, dD̃
1,1 ≈ 0.2327, and unit-volume scale ratios ΛD̃4 (∞)/ΛZ4 (∞) ≈ 0.259, ΛD̃4 (3)/ΛZ4 (3) ≈
0.290, and ΛD̃4 (2)/ΛZ4 (2) ≈ 0.334. In unit-link-length normalization (alink = 21/4 aphys ), the SU(2)
ratio becomes 2−1/4 · 0.334 ≈ 0.281 (trending toward the body-centered hypercubic benchmark
ΛBCH /ΛH ≈ 0.29 of Di Giacomo–Maggiore–Panagopoulos [9] alongside Celmaster [3] as m20 → 0+ ).
3
Writing ∆d1,1 = + 64
− ∆κpol gives ∆κpol ≈ −0.0158: the exact rational 8-optical-mode cosine3
softening excess + 64 = +0.046875 accounts for ∼ 75% of ∆d1,1 , reinforced by −∆κpol ≈ +0.0158
(∼ 25%) from the non-cosine magnetic polarization loop. We explicitly separate this numerical
continuum benchmark from the unconditionally interval-certified entries of Tables 1–3.

5

Independent Verification, Zero-Float Certification, and Lean 4
Checks

All quantitative and algebraic claims in Theorems 2.1–4.1 are backed by three reproducible verification
layers:
1. Zero-float outward-rounded interval certifier (src/certify_ym232.py). AST-audited
to contain zero IEEE-754 floating-point literals, zero float() calls, and no numpy, scipy,
or math imports. It certifies all 24 rows of Tables 1–3 into ym232_certified.json under
artifacts/ (exiting with CERTIFIED_YM232_OK rows=24): 70-digit Bessel Taylor-2 midpoint
plus Gaussian-moment tail integration for Table 1; 45-digit Bessel derivatives and 20-digit
complex Hermitian Cholesky Moyal inversions (with defensive outward-rounded Hermiticity
checks) on the L = 4 (12 orbits) and L = 6 (72 orbits) tori for Table 2 and Table 3 Part B;
and 65-digit evaluations for Table 3 Part A.
2. Independent pytest verification suite (tests/test_ym232.py, 7/7 passing). Independently checks: (i) strict zero-float AST audit; (ii) 24-row certified JSON schema; (iii) SciPy
4
4
quadrature cross-check of Table 1 (W4 , cZdia , dZ1,1 = 0.1699559949, and all ΛMS /ΛZ4 (N )) plus
direct checks of the uniform asymptotic Bessel tail bounds at x ∈ {120, 200, 500, 2000, 105 };
(iv) translation invariance (< 10−13 ) and exact hop counts (564/130/140, 75/45/45 displacements) of the 12 × 12 D̃4 Weyl symbol; (v) order-32 pointwise symmetry (< 10−13 ) and live
8


(a) Certified ΛMS /ΛZ4 (N ) (Table 1)

(b) 5-Channel Moyal Split (Table 3)

ΛMS /ΛZ4 (N )

0.04

∞

40

0.03

6

35

Channel value (L = 6, m2 = 1)
+0.0355

4

+0.0165
+0.0122

0.02
3

30

0.01
cM2 +0.0005

25
0

2

20

4

certified dZ
1,1 ∈ [0.169954, 0.169958]
0

0.0625

0.125

0.25

cV1

-0.01

1/N 2

cV2

cPB

−2cFP
−0.0086

Figure 1: Visual synthesis of certified results. (a) Unconditionally zero-float certified ratios
ΛMS /ΛZ4 (N ) for N ∈ {2, 3, 4, 6, ∞} plotted against 1/N 2 (Table 1), showing the exact exponential
1
exp(−3π 2 /(11N 2 )) suppression from the − 8N
cosine-softening term. (b) Exact 5-channel multi-band
2
2
4
Moyal decomposition of dχD̃
charged /dm on the 1296-site half-shifted torus (L = 6, m = 1, Table 3
Part B), showing dominant paramagnetic cV1 , contact cV2 , and Poisson-bracket cPB contributions
partially offset by the negative orbital Moyal curvature cM2 .

finite-B D̃4 M ∈ {12, 16} Richardson match (< 3×10−5 ) against (8) at k2 = k3 = π/2, m2 = 4;
(vi) full unreduced L = 4 (256-point) and L = 6 (1296-point) torus verification (zero symmetry
shortcuts) matching all 8 rows of Table 2 and Rows 5–8 of Table 3; and (vii) independent
verification of all scaling factors in Table 3 Part A.
3. Zero-axiom Lean 4.36.0 arithmetic consistency checks (lean/Core.lean). Five
standalone Nat decide lemmas compiled under -DwarningAsError=true and checked via
#print axioms (does not depend on any axioms), verifying the underlying integer and
rational arithmetic identities (not formalizing Bessel integrals, Lie algebras, or spectral
operators):
• ym232_all_sun_one_over_N_matching,
• ym232_exact_lambda_scaling_exponent,
• ym232_bessel_hankel_and_beta0_cancellation,
• ym232_d4_weyl_hops_and_order32_orbits,
• ym232_su2_scaling_exponent_bounds.

6

Outlook

The zero-float Bessel certification on Z4 and the exact 12 × 12 translation-invariant Weyl-symbol
Moyal machinery on D̃4 complete the one-loop background-field matching infrastructure alongside [5,
6, 7]. Natural next targets are: (i) upgrading Remark 4.2’s numerical continuum benchmark
2
+
4
dD̃
1,1 ≈ 0.2327 to an unconditional interval-certified bound at m0 → 0 via exact continuum-pole
subtraction in 4D spherical coordinates around the two D4∗ zeros; (ii) computing the exact single-step
b = 2 Bałaban effective-action coupling shift ∆(g0−2 ) = b0 (N ) ln 2 + cΛ
RG (N ) by applying (8) to
(1)
the fluctuation covariance CΛ (B) of [5]; and (iii) extending the multi-band Moyal formalism to
two-loop background-field matching [12] on D̃4 .

9


References
[1] T. Bałaban. Renormalization group approach to lattice gauge field theories. I. Generation of
effective actions in a small field approximation and a coupling constant renormalization in four
dimensions. Commun. Math. Phys., 109:249–301, 1987.
[2] T. Bałaban. Convergent renormalization expansions for lattice gauge theories. Commun. Math.
Phys., 119:243–285, 1988.
[3] W. Celmaster. Gauge theories on the body-centered hypercubic lattice. Phys. Rev. D, 26:2955–
2960, 1982.
[4] R. Dashen and D. J. Gross. Relationship between lattice and continuum definitions of the
gauge-theory coupling. Phys. Rev. D, 23:2340–2348, 1981.
[5] L. Eriksson. Exact all-SU(N ) Balaban single-step (b = 2) fluctuation-covariance spectrum, 4D
Hubbard–Stratonovich heat-kernel collapse, and block-commuting Combes–Thomas decay on
4D D̃4 vs. Z4 . AIRR Preprint ARR-2026-49D4VSMGP3803T2B, 2026.
[6] L. Eriksson. Exact all-SU(N ) constructive Newton–Kantorovich existence, uniqueness, and
quantitative Fréchet regularity of the Balaban Landau-gauge classical saddle-point minimizer
on 4D D̃4 /2D̃4 vs. Z4 /2Z4 . AIRR Preprint ARR-2026-2ZAG430E1A932R35, 2026.
[7] L. Eriksson. Exact all-SU(N ) non-abelian background-field magnetic plaquette Zeeman factorization, exact rational Wilson cosine-softening, Savvidy tachyon dispersion, and one-loop
asymptotic-freedom flow on 4D D̃4 vs. Z4 . AIRR Preprint ARR-2026-6XXQY9PF5F8CA8N6,
2026.
[8] H. Fukuyama. Theory of orbital magnetism of Bloch electrons: Coulomb interactions. Prog.
Theor. Phys., 45:704–729, 1971.
[9] A. Di Giacomo, M. Maggiore, and H. Panagopoulos. The Λ parameter of lattice gauge theories
on the body-centered hypercubic lattice. Phys. Rev. D, 36:2563–2566, 1987.
[10] A. Hasenfratz and P. Hasenfratz. The connection between the Λ parameters of lattice and
continuum QCD. Phys. Lett. B, 93:165–169, 1980.
[11] A. Jaffe and E. Witten. Quantum Yang–Mills theory. The Millennium Prize Problems, Clay
Math. Inst., pages 129–152, 2006.
[12] M. Lüscher and P. Weisz. Computation of the relation between the bare lattice coupling and
the MS coupling in SU(N ) gauge theories to two loops. Nucl. Phys. B, 452:234–260, 1995.
[13] L. M. Roth. Theory of Bloch electrons in a magnetic field. J. Phys. Chem. Solids, 23:433–446,
1962.
[14] G. N. Watson. Three triple integrals. Q. J. Math., 10:266–276, 1939.

10
