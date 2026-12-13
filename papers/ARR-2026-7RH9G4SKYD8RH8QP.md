# Diamagnetic Exponential-Majorant Lieb-Thirring Bounds, Critical Ball Hardy-Lieb-Thirring Decomposition, and Improved Stability Constants for Relativistic Matter

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7RH9G4SKYD8RH8QP/](https://airr.science/papers/ARR-2026-7RH9G4SKYD8RH8QP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7RH9G4SKYD8RH8QP/ARR-2026-7RH9G4SKYD8RH8QP-v1.pdf](https://airr.science/papers/ARR-2026-7RH9G4SKYD8RH8QP/ARR-2026-7RH9G4SKYD8RH8QP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7RH9G4SKYD8RH8QP` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluís Eriksson
- **Subjects:** Mathematical Physics, Mathematics, Quantum Mechanics, Spectral Theory
- **Keywords:** stability of relativistic matter, Lieb-Thirring inequality, magnetic fields, diamagnetic inequality, completely monotone majorant, Hardy-Lieb-Thirring inequality, Barta inequality, Birman-Schwinger principle, Thomas-Fermi-Weizsacker theory, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267rh9g4skyd8rh8qp.v1](https://n2t.net/ark:/77985/a1arr20267rh9g4skyd8rh8qp.v1)

## How to Cite

> Lluís Eriksson (2026). Diamagnetic Exponential-Majorant Lieb-Thirring Bounds, Critical Ball Hardy-Lieb-Thirring Decomposition, and Improved Stability Constants for Relativistic Matter. AIRR.SCIENCE, ARR-2026-7RH9G4SKYD8RH8QP (v1). https://airr.science/papers/ARR-2026-7RH9G4SKYD8RH8QP/

```bibtex
@article{arr_2026_7rh9g4skyd8rh8qp,
  author  = {Lluís Eriksson},
  title   = {{Diamagnetic Exponential-Majorant Lieb-Thirring Bounds, Critical Ball Hardy-Lieb-Thirring Decomposition, and Improved Stability Constants for Relativistic Matter}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7RH9G4SKYD8RH8QP (v1)},
  url     = {https://airr.science/papers/ARR-2026-7RH9G4SKYD8RH8QP/},
}
```

## Abstract

We establish four interconnected, rigorously certified improvements to longstanding quantitative constants in relativistic spectral theory and the quantum-mechanical stability of relativistic matter, valid for arbitrary magnetic vector potentials A in L^2_loc(R^3;R^3) as well as for A=0. First, we introduce a diamagnetic exponential-majorant refinement of the low-momentum averaged Rumin-Frank-Hundertmark-Jex-Nam method: whenever (1-g(1/u))^2 is majorized pointwise on [0,inf) by a completely monotone function Psi(u) = int_0^inf e^{-au} d mu(a) (d mu >= 0), the relativistic heat-kernel diamagnetic inequality transfers the spectral bound verbatim to |p+A|. A one-line computer-free choice yields L^{mag}_{1,3,1/2} <= (32/9) L^{cl} = 4/(27 pi^2) ~ 0.015011; an explicit piecewise-rational filter with Psi(u) = (166/125) e^{-33u/4} certifies L^{mag}_{1,3,1/2} <= (194906689634304/101097007251625) L^{cl} <= 0.00813913 and K^{mag}_{3,1/2} >= 2.348814, improving Daubechies' 1983 magnetic constant (0.0258, K >= 1.63) by a factor of 3.17. Second, for the critical relativistic Coulomb operator H^A_{B_R} = (|p+A| - 2/(pi|x|))_{B_R} on a ball B_R, we decouple the l=0 radial channel from l>=1 via Herbst-Yafaev subcriticality c_l >= pi/2, derive a closed-form Barta ground-state floor lambda_1^(0) >= 1119/2000 = 0.5595, obtain a zero-discretization odd-extension trace deflation lambda_2^(0) >= 0.888705, and apply direct heat-kernel diamagnetic minimization inf_{t>0} (te)^{-1} e^{t Lambda} Tr e^{-t H_{B_1}} to eliminate the 6(e/4)^3 penalty on the radial ground state, certifying M_0 <= 0.686248 (6.53x sharper than Lieb-Yau 4.4827) and M_A <= 0.892408 (9.46x sharper than Frank-Lieb-Seiringer 8.4411). Third, inserting these spectral bounds into a self-contained trigonometric localization at the critical nuclear charge Z*alpha = 2/pi proves stability for q*alpha <= 1/27 (alpha <= 1/53 for q=2) with arbitrary magnetic fields (2.51x FLS 2007 1/133), and for q*alpha <= 1/25 (alpha <= 1/49 for q=2) at A=0 using peer-reviewed FHJN 2021 (1.92x Lieb-Yau 1/94, with wider margin via Carvalho Corso-Ried 2024). Fourth, in the Lieb-Loss-Siedentop Thomas-Fermi-Weizsacker framework, combining K^{mag}_{3,1/2} >= 2.348814 with the published Lewin-Lieb-Seiringer (2022) Lieb-Oxford bound c_LO <= 1.5765 raises the rigorous critical fine-structure constant for q=2 electrons across unity to alpha_c >= 1.182528 > 1 with arbitrary magnetic fields (alpha_c >= 1.215669 at A=0 via FHJN 2021, alpha_c >= 1.220898 via CCR24; vs 0.770 in 1996, and alpha_c >= 1.109675 > 1 even with Lieb-Oxford 1981 1.68) and raises Z_max at alpha=1/137 from 59 to 66; substituting our companion certified bound c_LO <= 1.564862 (ARR-2026-6V6MPEZ1JY8AF888) tightens alpha_c further to 1.191322 (magnetic) and 1.229978 (A=0). All rational and interval steps are independently verified by a zero-float 35-digit mpmath.iv certifier, 31 standalone Init-only Lean 4.36.0 theorems, and 10/10 adversarial pytest checks.

## Full Text

Diamagnetic Exponential-Majorant Lieb–Thirring
Bounds,
Critical Ball Hardy–Lieb–Thirring Decomposition, and
Improved Stability Constants for Relativistic Matter
Lluís Eriksson
AIRR Science Identifier: ARR-2026-7RH9G4SKYD8RH8QP
Companion repository: https://github.com/lluiseriksson/relativistic-matter-stability-bounds

December 10, 2026

Abstract
We establish four interconnected, rigorously certified improvements to longstanding quantitative constants in relativistic spectral theory and the quantum-mechanical stability of relativistic matter, valid for arbitrary magnetic vector potentials A ∈ L2loc (R3 ; R3 ) as well as
for A = 0. First, we introduce a diamagnetic exponential-majorant refinement of the lowmomentum averaged Rumin–Frank–Hundertmark–Jex–Nam method: whenever the momentumfilter defect
− g(1/u))2 is majorized pointwise on [0, ∞) by a completely monotone function
R ∞ (1−au
Ψ(u) = 0 e
dµ(a) (dµ ≥ 0), the relativistic heat-kernel diamagnetic inequality transfers
the spectral bound verbatim to |p + A|. A one-line choice φ(s) = e−s , f = 1[0,1] , Ψ(u) = e−2u
32 cl
4
already yields Lmag
1,3,1/2 ≤ 9 L1,3,1/2 = 27π 2 ≈ 0.015011; an explicit piecewise-rational filter with
−33u/4
Ψ(u) = 166
certifies
125 e

Lmag
1,3,1/2 ≤

194 906 689 634 304 cl
L
≤ 0.00813913,
101 097 007 251 625 1,3,1/2

mag
K3,1/2
≥ 2.348814,

improving Daubechies’ 1983 magnetic constant (0.0258, K ≥ 1.63) by a factor of 3.17. Second,
2
for the critical relativistic Coulomb operator HBAR = (|p + A| − π|x|
)BR on a ball BR , we decouple
the ℓ = 0 radial channel from ℓ ≥ 1 via the Herbst–Yafaev subcriticality cℓ ≥ π/2, derive a
√
(0)
3 2
closed-form Barta ground-state floor λ1 ≥ 1119
1 − r(1 − 19
2000 = 0.5595 for h(r) =
50 r − 50 r ),
(0)
obtain a zero-discretization odd-extension trace deflation λ2 ≥ 0.888705, and apply direct
heat-kernel diamagnetic minimization inf t>0 (te)−1 etΛ Tr e−tHB1 to eliminate the 6(e/4)3 penalty
on the radial ground state. This certifies
M0 ≤ 0.686248

(6.53 × vs. Lieb–Yau 4.4827),

MA ≤ 0.892408

(9.46 × vs. Frank–Lieb–Seiringer 8.4411).

Third, inserting these spectral bounds into a self-contained trigonometric localization at the
critical nuclear charge Zα = 2/π proves stability of relativistic matter for qα ≤ 1/27 (α ≤ 1/53
for q = 2) with arbitrary magnetic fields, improving the 2007 Frank–Lieb–Seiringer constant
α ≤ 1/133 by a factor of 2.51, and for qα ≤ 1/25 (α ≤ 1/49 for q = 2) at A = 0 using
peer-reviewed non-magnetic relativistic Lieb–Thirring bounds (Frank–Hundertmark–Jex–Nam
2021, with wider margin via Carvalho Corso–Ried 2024), improving the 1988 Lieb–Yau constant
α ≤ 1/94 by a factor of 1.92. Fourth, in the Lieb–Loss–Siedentop Thomas–Fermi–Weizsäcker
mag
framework, combining K3,1/2
≥ 2.348814 with the published Lewin–Lieb–Seiringer (2022) Lieb–
Oxford bound cLO ≤ 1.5765 already raises the rigorous critical fine-structure constant for q = 2
electrons across unity to αc ≥ 1.182528 > 1 with arbitrary magnetic fields (αc ≥ 1.215669 at
A = 0 via Frank–Hundertmark–Jex–Nam 2021, αc ≥ 1.220898 via Carvalho Corso–Ried 2024;
vs. 0.770 in 1996, and αc ≥ 1.109675 > 1 even with the 1981 Lieb–Oxford constant 1.68) and
increases the admissible nuclear charge at α = 1/137 from Z = 59 to Z = 66; substituting

1


our companion certified bound cLO ≤ 1.564862 tightens αc further to 1.191322 (magnetic) and
1.229978 (A = 0). All rational and interval steps are independently verified by a zero-float
35-digit mpmath.iv certifier, 31 standalone Init-only Lean 4.36.0 theorems, and an adversarial
pytest suite.

1

Introduction and Main Results

The stability of relativistic matter concerns the many-body Chandrasekhar–Coulomb Hamiltonian
with magnetic vector potential A ∈ L2loc (R3 ; R3 ),
HN,K (A) =

N q
X


(pi + A(xi ))2 + m2 − m + αVN,K (x1 , . . . , xN ; R1 , . . . , RK ),

(1)

i=1
2
3
q
acting on the N -fermion Hilbert space N
i=1 L (R ; C ) with q ∈ N spin states (q = 2 for physical electrons), electron mass m ≥ 0, fine-structure constant α > 0, distinct nuclear positions
R1 , . . . , RK ∈ R3 , nuclear charges Z1 , . . . , ZK > 0, and total Coulomb interaction

V

VN,K =

X
1≤i<j≤N

−1

|xi − xj |

−

N X
K
X

Zk |xi − Rk |−1 +

i=1 k=1

X

Zk Zl |Rk − Rl |−1 .

1≤k<l≤K

∞
3
Here p = −i∇, |p + A| := ((p + A)2 )1/2 is defined
p via the closed magnetic quadratic form on Cc (R ),
2
2
and units are chosen with ℏ = c = 1. Since (p + A) + m − m ≥ |p + A| − m, stability of the
second kind (HN,K (A) ≥ −C(N + K) uniformly in N, K, the nuclear positions {Rk }, and A) is
equivalent to nonnegativity HN,K (A) ≥ 0 in the massless scale-invariant limit m = 0 [13, 14].
Two independent necessary conditions govern stability: by Kato’s inequality |p| ≥ π2 |x|−1 [9] and
the single-atom instability theorem, every nuclear charge must satisfy Zk α ≤ 2/π; simultaneously,
even for arbitrarily small Z > 0, collapse occurs for sufficiently many nuclei whenever α >
128/(15π) ≈ 2.7162 [3, 14]. On the sufficiency side, four foundational quantitative benchmarks have
stood unchanged for decades:

1. Magnetic
relativistic Lieb–Thirring inequality [2]: Daubechies proved Tr(|p + A| − V )− ≤
R
mag
mag
cl
L1,3,1/2 R3 V+4 dx with Lmag
1,3,1/2 ≤ 0.0258 ≈ 6.11 L1,3,1/2 (dual kinetic constant K3,1/2 ≥ 1.63),
1
3
cl
2 1/3 . While Fourier-based methods [1, 8, 16] recently
where Lcl
1,3,1/2 = 24π 2 and K3,1/2 = 4 (6π )
reduced the non-magnetic constant to 1.75177 Lcl
1,3,1/2 , they rely on exact momentum-space
diagonalization and do not apply to arbitrary A ∈ L2loc (R3 ; R3 ), where Laptev–Weidl dimensional
lifting is unavailable for σ = 1/2.

2. Critical relativistic ball Hardy–Lieb–Thirring inequality [6, 14]: Let HBAR be the Friedrichs
2
realization of |p + A| − π|x|
on L2 (BR ) (functions supported in BR = {|x| ≤ R}). Lieb and
Yau [14, Thm. 11] proved TrL2 (BR ) (HB0 R − Λ)− ≤ M0 R3 Λ4 with M0 = 4.4827 (compared with
1
the free semiclassical constant 18π
≈ 0.017684), and Frank, Lieb, and Seiringer [6, Sec. 4]
transferred this to arbitrary A at the cost of 6(e/4)3 ≈ 1.8830, yielding MA = 8.4411.
3. Critical-charge (Zα = 2/π) stability of relativistic matter [6, 14]: Stability at Zk α ≤ 2/π was
established for qα ≤ 1/47 (α ≤ 1/94 at q = 2) without magnetic fields [14, Thm. 2], and for
qα ≤ 1/66.5 (α ≤ 1/133 at q = 2, narrowly above the physical value 1/137.036) with arbitrary
magnetic fields [6, Thm. 2.1].
4. Subcritical Thomas–Fermi–Weizsäcker (TFW) stability [15]: Lieb, Loss, and Siedentop proved
stability with arbitrary magnetic fields for π2 Z + 2.2159 q 1/3 Z 2/3 + 1.0307 q 1/3 ≤ α−1 , giving
αc ≥ 0.770 for q = 2 (as Z → 0) and Z ≤ 59 at α = 1/137.
In this paper we sharpen all four benchmarks simultaneously through two new functional-analytic
mechanisms—a completely monotone exponential-majorant principle for diamagnetic Rumin–FHJN
2


Table 1: Comparison of longstanding published relativistic spectral and stability constants against
the certified bounds established in this work.
Quantity / Stability Regime

Previous Best

This Work (Certified)

Improvement

Magnetic LT Lmag
1,3,1/2 (|p + A|)
mag
Magnetic kinetic K3,1/2
(|p + A|)

0.0258 [2]
0.00813913 (1.92792 Lcl ) 3.17× smaller
1.63 [2]
2.348814 (0.80347 K cl )
+44.1%
Ball HLT M0 (A = 0)
4.4827 [14]
0.686248
6.53× smaller
Ball HLT MA (arbitrary A)
8.4411 [6]
0.892408
9.46× smaller
Critical Zα = 2/π, arb. A (all q ≥ 1)
qα ≤ 1/66.5 [6]
qα ≤ 1/27
2.46× larger
Critical Zα = 2/π, arb. A (q = 2)
α ≤ 1/133 [6]
α ≤ 1/53
2.51× larger
Critical Zα = 2/π, A = 0 (all q ≥ 1)
qα ≤ 1/47 [14]
qα ≤ 1/25
1.88× larger
Critical Zα = 2/π, A = 0 (q = 2)
α ≤ 1/94 [14]
α ≤ 1/49
1.92× larger
TFW αc (q = 2, arb. A; LLS22)
0.770 [15]
1.182528 > 1 (1.191322† )
+53.6%
TFW αc (q = 2, A = 0; FHJN21+LLS22)
0.770 [15]
1.215669 > 1 (1.229978‡ )
+57.9%
TFW Zmax at α = 1/137 (q = 2)
59 [15]
66 (both A ̸= 0 and A = 0) +7 elements

† With companion c
LO ≤ 1.564862 [4]; classic [12] (1.68) already yields 1.109675 > 1.
‡ With [1, 4]; combining [1] with published [11] (1.5765) yields 1.220898 > 1.

inequalities, and an exact SO(3) + logarithmic ground-state Barta–deflation decomposition for
HBA1 —coupled with a self-contained localization certificate. Crucially, every headline stability
threshold in Theorems 1.3–1.4 holds using only peer-reviewed published external constants ([8, 11],
and even [12] for αc > 1), with optional refinements from [1, 4] tabulated separately. Our four main
results are stated below and summarized in Table 1.
Theorem 1.1 (Diamagnetic exponential-majorant fractional Lieb–Thirring inequality).
Let d ≥ 1,
R∞
2
d
d
0
< σ ≤ 1, p := d/(2σ),
and A ∈ Lloc (R ; R ). Let f, φ : R
→ [0, ∞) satisfy 0 f (t)2 dt =
R∞
R∞
R+
∞
2
φ(s) ds = 1 with 0 φ(s) ds < ∞, and define g(t) := 0 φ(s)f (st) ds. Suppose Ψ(u) =
R0∞ −au
dµ(a) (dµ ≥ 0) is a completely monotone function satisfying
0 e
1 − g(1/u)

2

≤ Ψ(u)

for all u ≥ 0.

(2)

Then for every density matrix 0 ≤ γ ≤ 1 on L2 (Rd ) and every V ∈ L1+p (Rd ),
Tr |p + A|2σ γ
with


Lmag
1,d,σ
Lcl
1,d,σ

mag
≥ Kd,σ

=

Z

Tr |p + A|2σ − V − ≤ Lmag
1,d,σ

γ(x, x)1+1/p dx,


Rd

cl
Kd,σ
mag
Kd,σ

!p


≤

p+1
p

p

(p + 1)

2

Z ∞

φ

2

p

0

Γ(p + 1)

Z ∞

Z
Rd

V (x)1+p
+ dx, (3)

a−p dµ(a).

0

(4)

In particular:
(a) (Closed-form exponential bound) Taking f = 1[0,1] , φ(s) = e−s , and Ψ(u) = e−2u yields
Lmag
1,d,σ
Lcl
1,d,σ


≤

p+1
p

p

(p + 1)2

Γ(p + 1)
,
4p

(5)

mag
32 cl
4
which for d = 3, σ = 1/2 (p = 3) gives Lmag
1,3,1/2 ≤ 9 L1,3,1/2 = 27π 2 ≤ 0.015011 and K3,1/2 ≥
mag
181/3 cl
81 cl
4 K3,1/2 ≥ 1.915324, and for d = 2, σ = 1/2 (p = 2) gives L1,2,1/2 ≤ 32 L1,2,1/2 .

(b) (Certified piecewise-rational bound for d = 3, σ = 1/2) Using the explicit cubic φ(s) =
24
3
54
675
2
11 (1 − s) (1 + 2 s)1[0,1] (s), piecewise-rational f (t) with breakpoints t1 = 113 , t0 = 452 , and
−33u/4 ,
single-exponential majorant Ψ(u) = 166
125 e
Lmag
1,3,1/2
Lcl
1,3,1/2
Lmag
1,3,1/2

≤

194 906 689 634 304
≤ 1.927918,
101 097 007 251 625

≤ 0.00813913,
3

mag
K3,1/2

≥ 2.348814.

(6)


Theorem 1.2 (Critical relativistic ball Hardy–Lieb–Thirring constants). Let R > 0 and A ∈
2
L2loc (R3 ; R3 ), and let HBAR be the Friedrichs realization of |p+A|− π|x|
on L2 (BR ) (with HBR := HB0 R ).
Then for every Λ ≥ 0,
TrL2 (BR ) HBR − Λ − ≤ M0 R3 Λ4 ,


TrL2 (BR ) HBAR − Λ − ≤ MA R3 Λ4 ,

(7)

M0 ≤ 0.686248,

MA ≤ 0.892408.

(8)


with certified constants
In particular, for any density matrix 0 ≤ γ ≤ q, any C > 0, and any bounded χ supported in BR ,
2
Tr χγχ(|p + A| − π|x|
−C
R ) ≥ −MA


qC 4
∥χ∥2∞ ,
R

with MA replaced by M0 when A = 0.
Theorem 1.3 (Critical-charge stability of relativistic matter at Zα = 2/π). Let m ≥ 0, q ∈ N,
and Zk α ≤ 2/π for all k = 1, . . . , K. Then HN,K (A) ≥ −N m uniformly in N, K, the nuclear
coordinates {Rk }, and all A ∈ L2loc (R3 ; R3 ) provided that
qα ≤

1
27

(arbitrary q ≥ 1),

α ≤

or

1
53

(physical electrons q = 2).

(9)

In the absence of a magnetic field (A = 0), using the peer-reviewed fractional relativistic Lieb–
cl
Thirring bound L1,3,1/2 ≤ (1/0.826)3 Lcl
1,3,1/2 < 1.7745 L1,3,1/2 of Frank, Hundertmark, Jex, and Nam
[8, Thm. 2] (explicitly proved for (−∆)σ at d = 3, σ = 1/2, and tightened with wider margin by [1,
Cor. 1.5], 1.75177 Lcl
1,3,1/2 ), stability holds for
qα ≤

1
25

(arbitrary q ≥ 1),

α ≤

or

1
49

(physical electrons q = 2).

(10)

Theorem 1.4 (Subcritical TFW stability breaking αc > 1). Let m ≥ 0, q ∈ N, and Zk ≤ Z for
all k = 1, . . . , K. Using the published Lewin–Lieb–Seiringer 3D Lieb–Oxford constant cLO ≤ 1.5765
[11], HN,K (A) ≥ −N m uniformly in N, K, {Rk }, and A ∈ L2loc (R3 ; R3 ) whenever
π
1
Z + 1.538948 q 1/3 Z 2/3 + 0.671190 q 1/3 ≤ .
2
α

(11)

In particular, for q = 2 electrons in an arbitrary magnetic field, relativistic matter is stable for
α ≤ 1.182528 (for sufficiently small Z) and for all Z ≤ 66 at α = 1/137 (even with the classical
1981 Lieb–Oxford constant cLO ≤ 1.68 [12], Theorem 1.1(b) already yields α ≤ 1.109675 > 1 and
Z ≤ 66). When A = 0, using [8, Thm. 2] and [11] (cLO ≤ 1.5765) tightens (11) to
1
π
Z + 1.496993 q 1/3 Z 2/3 + 0.652892 q 1/3 ≤ ,
2
α

(12)

yielding α ≤ 1.215669 (as Z → 0) and Z ≤ 66 at α = 1/137 (and α ≤ 1.220898, Z ≤ 66 with [1,
Cor. 1.5]). Substituting the companion certified bound cLO ≤ 1.564862 [4] further improves the
constant term to 0.666235 q 1/3 (α ≤ 1.191322, arbitrary A) and 0.645297 q 1/3 (α ≤ 1.229978, A = 0
with [1]), with Z ≤ 66 throughout.

2

Diamagnetic Exponential-Majorant Lieb–Thirring Bounds

We now prove Theorem 1.1. The key observation is that in the low-momentum averaged Rumin–
FHJN operator inequality [8, 16], every algebraic step uses only the spectral theorem for a nonnegative
self-adjoint operator TA = |p + A|2σ ; the Fourier transform enters exclusively at the final step when
bounding the diagonal of (1 − g(E/TA ))2 . Dominating (1 − g(1/u))2 by a completely monotone
function Ψ(u) lets us replace the Fourier transform by the semigroup-squaring diamagnetic inequality.
4


Figure 1: Summary of the four certified pillars: (a) Pillar 1 diamagnetic filter defect h(u)2 and
−33u/4 ; (b) Pillar 2 closed-form Barta
single-exponential completely monotone majorant Ψ(u) = 166
125 e
potential Wh (r) and certified ground-state floor λ1 = 0.5595; (c) Pillar 3 critical-charge Zα = 2/π
stability thresholds vs. [6, 14]; (d) Pillar 4 subcritical TFW stability domain in (Z, α) crossing
αc = 1 vs. [15].
Lemma 2.1 (Diagonal heat-kernel diamagnetic inequality). Let d ≥ 1, 0 < σ ≤ 1, p = d/(2σ), and
A ∈ L2loc (Rd ; Rd ). Let TA := ((p + A)2 )σ . Then for every t > 0, the integral kernel of e−tTA satisfies
for almost every x ∈ Rd :
(d)

2σ

e−tTA (x, x) ≤ e−t|p| (x, x) =

|B1 |
Γ(p + 1) t−p ,
(2π)d

(13)

(d)

where |B1 | = π d/2 /Γ(1 + d/2) is the volume of the unit ball in Rd . In particular, for d = 3, σ = 1/2
(p = 3), e−t|p+A| (x, x) ≤ π21t3 .
2

2

Proof. By Simon’s diamagnetic inequality [17], |(e−τ (p+A) ψ)(x)| ≤ (e−τ p |ψ|)(x) a.e.
for all τ > 0
R
σ
and ψ ∈ L2 (Rd ). For 0 < σ < 1, the Bernstein subordination formula e−tλ = 0∞ e−τ λ dηt,σ (τ )
with a nonnegative Lévy stable probability measure dηt,σ on (0, ∞) (for σ = 1/2, dηt,1/2 (τ ) =
2
√ t
e−t /(4τ ) dτ , cf. [15, Eq. (5.4)]) yields the pointwise kernel domination |e−tTA (x, y)| ≤
2 πτ 3/2
2σ

e−t|p| (x, y) a.e. on Rd × Rd . By the semigroup property e−tTA = e−(t/2)TA e−(t/2)TA and selfadjointness,
e

−tTA

(x, x) =

Z

e
Rd

−(t/2)TA

2

(x, y) dy ≤

Z
Rd

5

2σ

e−(t/2)|p| (x, y)

2

2σ

dy = e−t|p| (x, x).


By Fourier inversion,
e

−t|p|2σ

1
(x, x) =
(2π)d

(d)

Z

(d)

−t|ξ|2σ

e
Rd

d |B1 |
dξ =
(2π)d

Z ∞

rd−1 e−tr

2σ

dr

0

(d)

∞
|B1 |
|B1 |
sp−1 e−ts ds =
p
Γ(p + 1) t−p ,
d
(2π)
(2π)d
0

=

Z

1 1/(2σ)−1
using the substitution s = r2σ , dr = 2σ
s
ds, and p Γ(p) = Γ(p + 1). For d = 3, σ = 1/2,
(3)

|B1 |/(2π)3 = 6π1 2 and Γ(4) = 6, giving π21t3 .
Proof of Theorem 1.1. Let TA = |p + A|2σ ≥ 0 and let 0 ≤ γ ≤ 1 be a finite-rank density matrix on
R
R
1/2
1/2
L2 (Rd ) with TA γTA trace class. Since 0∞ f (t)2 dt = 1, for every λ > 0 we have 0∞ f (s/λ)2 ds = λ,
so the spectral theorem and Tonelli’s theorem give
Tr(TA γ) =

Z ∞
0

Z ∞

Z

Tr f (s/TA )γf (s/TA ) ds =


Rd

0


f (s/TA )γf (s/TA ) (x, x) ds dx.


(14)

Fix E > 0. Because
φ ≥ 0 satisfies 0∞ φ = 1, for every ψ ∈ L2 (Rd ) applying Cauchy–Schwarz in
R∞
s ∈ (0, ∞) to 0 φ(s/E) γ 1/2 f (s/TA )ψ ds yields
R

ψ, g(E/TA )γg(E/TA )ψ = E

−2

≤E

−2

=E

−1

Z ∞Z ∞
0
0
Z
∞

φ(s/E)φ(s′ /E) γ 1/2 f (s/TA )ψ, γ 1/2 f (s′ /TA )ψ ds ds′
2

Z ∞

φ(s/E) ds

0

∥φ∥22

0

Z ∞
0


ψ, f (s/TA )γf (s/TA )ψ ds

ψ, f (s/TA )γf (s/TA )ψ ds,

where ∥φ∥22 := 0∞ [φ(s)]2 ds and we substituted u = s/E in the first factor. Thus, as bounded
self-adjoint operators,
R

E g(E/TA )γg(E/TA ) ≤ ∥φ∥22

Z ∞
0

f (s/TA )γf (s/TA ) ds.

Next, for any ε > 0, the elementary operator inequality γ ≤ (1 + ε)g(E/TA )γg(E/TA ) + (1 + ε−1 )(1 −
g(E/TA ))2 (using 0 ≤ γ ≤ 1, cf. [8, Eq. (25)]) combined with the majorant hypothesis (2) and the
spectral theorem for TA ≥ 0 yields
Eγ ≤ (1 + ε)∥φ∥22

Z ∞

f (s/TA )γf (s/TA ) ds + (1 + ε−1 )E

0

Z ∞

e−(a/E)TA dµ(a).

0

(15)

Passing to the diagonal at x ∈ Rd (by testing (15) against a mollified delta sequence at a Lebesgue
point x of γ(x, x) and applying Fatou’s lemma) and invoking Lemma 2.1 gives
Eγ(x, x) ≤

(1 + ε)∥φ∥22

Z ∞
0

f (s/TA )γf (s/TA ) (x, x) ds + (1 + ε


−1

(d)
1+p |B1 |
AΨ ,
)E
(2π)d

−p dµ(a). Optimizing first over ε > 0 (which replaces (1 + ε)X +
where AΨ := Γ(p +√1) 0∞ a√
√
√
√
−1
(1 + ε )Y√ ≥ Z by X ≥ [ Z − Y ]+ ) and then over E > 0 (maximizing E[ ρ − cE p ]2+ at
√
ρ
cE p = p+1 ) yields

R

∥φ∥22

Z ∞
0

p2
f (s/TA )γf (s/TA ) (x, x) ds ≥
(p + 1)2+2/p


(2π)d

!1/p

γ(x, x)1+1/p .

(d)
|B1 |AΨ

(d) 1/p

cl = p (2π)d /|B |
Integrating over x ∈ Rd , using (14), and dividing by Kd,σ
1
p+1
mag
Kd,σ
cl
Kd,σ

≥

−1/p
p
(p + 1)−2/p ∥φ∥2p
.
2 AΨ
p+1

6

produces


R 1+1/p

By standard Legendre duality between Tr(TA γ) ≥ K ργ
and Tr(TA − V )− ≤ L V+1+p (where
L/Lcl = (K cl /K)p ), raising the reciprocal to the power p proves (4).
R

Proof of (a). Take fR(t) = 1[0,1] (t) and φ(s) = e−s . Then 0∞ f 2 = 0∞ φ = 1, ∥φ∥22 = 0∞ e−2s ds =
1/2, and g(1/u) = 0u e−s ds = 1 − e−u , so (1 − g(1/u))2 = e−2u is itself completely monotone
−p
with dµ = δ2 . Thus AΨ = Γ(p + 1)2−p , ∥φ∥2p
2 AΨ = Γ(p + 1)4 , and (4) gives (5). At p = 3:
mag
32
1
4
3
(4/3) · 16 · 6/64 = 32/9, so L1,3,1/2 ≤ 9 · 24π2 = 27π2 . At p = 2: (3/2)2 · 9 · 2/16 = 81/32.
R

R

R

Proof of (b). For d = 3, σ = 1/2 (p = 3), define the nonnegative cubic polynomial
φ(s) :=


24
3 
24 − 12s − 48s2 + 36s3
(1 − s)2 1 + s 1[0,1] (s) =
1[0,1] (s),
11
2
11

(16)

54
and the continuous, non-increasing piecewise-rational filter with breakpoints t1 = 113
and t0 = 675
452 :

f (t) :=



1,






0 ≤ t ≤ t1 ,

2 t − t1
, t1 ≤ t ≤ t0 ,
3 t0 − t1






1 t0 3


,
t ≥ t0 .
3 t
1−

(17)

Direct rational
integration (formally
checked in RelativisticStability.lean,
Theorems 1–4)

R1
R∞
1296
17 13
1
675 452
8
2
2
verifies 0 φ = 1, ∥φ∥2 = 847 , and 0 f (t) dt = t0 25 + 25 · 27 + 45 = 452 · 675 = 1.
R
Let h(u) := 1 − g(1/u) = 1 − 01 φ(s)f (s/u) ds. For u ≥ u1 := 1/t1 = 113
54 , every s ∈ [0, 1] satisfies
452
s/u ≤ t1 , so f (s/u) = 1 and hence h(u) ≡ 0. On (0, u0 ] (u0 := 1/t0 = 675 ) and [u0 , u1 ], evaluating
the elementary polynomial and s−3 integrals explicitly gives
163 539 2 214 223 211 3
3807
u+
u −
u
1243
102 152
253 949 872 

7 516 169 531 559 4 307 546 875 3
675u
+
u −
u ln
,
2 295 706 842 880
63 487 468
452
16(54u − 113)4 (243u + 904)
hB (u) =
.
12 348 391 885 335 u
hA (u) = 1 −

(18)
(19)

Because f is non-increasing on [0, ∞) and φ ≥ 0, u 7→ f (s/u) is non-decreasing for each s, so
h(u) ≥ 0 is non-increasing on [0, u1 ]. Consequently, on any subinterval [ulo , uhi ] ⊂ [0, u1 ],
h(u)2 eau ≤ h(ulo )2 eauhi

∀ u ∈ [ulo , uhi ].

166
−4
2 au ≤ e33/40000 < 1.001 <
Take a = 33
4 and cmaj = 125 = 1.328. On [0, 10 ], h(0) = 1 gives h(u) e
−4
cmaj . Covering [10 , u0 ] with 16 000 uniform subintervals and [u0 , u1 ] with 8 000 uniform subintervals
in 35-digit outward-rounded mpmath.iv interval arithmetic (certify_cycle6.py, Block 1) certifies
2 au ≤ 1.312762 < 166 . Thus (2) holds
max[0,u0 ] hA (u)2 eau ≤ 1.327848 < 166
125 and max[u0 ,u1 ] hB (u) e
125
166 −33u/4
166
with Ψ(u) = 125 e
(dµ = 125 δ33/4 ). Substituting into (4) yields the exact rational bound

Lmag
1,3,1/2
Lcl
1,3,1/2

≤

1024
27


1296
847

3

·6·

166
·
125


4
33

3

=

194 906 689 634 304
≤ 1.92791751,
101 097 007 251 625

mag
and hence Lmag
1,3,1/2 ≤ 0.00813913 and K3,1/2 ≥ 2.34881482 (Figure 1a).

Remark 2.2 (Relation to semigroup Rumin bounds and computer-free benchmark). Semigroup and
heat-kernel variants of Rumin’s method have been studied for CLR and Lieb–Thirring inequalities
[5, 10, 16]; however, the sharp step-function cutoff 1[0,1] (u) in the original Rumin bound is not
completely monotone, so it does not transfer directly through e−t|p+A| . By
replacing the exact spectral
R ∞ −au
2
dµ(a), Theorem 1.1
defect (1 − g(1/u)) with a completely monotone majorant Ψ(u) = 0 e
preserves the low-momentum averaging gain of [8] under arbitrary A ∈ L2loc (Rd ; Rd ). In particular,
7


Part (a) is a purely pen-and-paper, four-line proof requiring zero computer assistance that already
mag
4
yields Lmag
1,3,1/2 ≤ 27π 2 ≈ 0.015011 (K3,1/2 ≥ 1.9153), improving Daubechies’ 1983 magnetic constant
(0.0258) by a factor of 1.72. Part (b) applies the same mechanism to an explicit piecewise-rational
filter whose closed-form defect h(u) is monotone on [0, u1 ], reducing the 35-digit interval check to
verifying h(ulo )2 eauhi ≤ 166
125 on finitely many subintervals and closing nearly 90% of the gap between
Daubechies (6.11 Lcl ) and the non-magnetic benchmark (1.75 Lcl ).

3

Critical Relativistic Ball Hardy–Lieb–Thirring Decomposition

By scaling x 7→ Rx, it suffices to prove Theorem 1.2 on the unit ball B1 = {|x| < 1} ⊂ R3 . Since
|p|, |x|−1 , and B1 are SO(3)-invariant, L2 (B1 ) = L2rad (B1 ) ⊕ L2⊥ (B1 ) decomposes the non-magnetic
operator as an exact orthogonal direct sum
(ℓ=0)

HB1 = HB1

(ℓ≥1)

⊕ HB1

(20)

.

Angular momentum channels ℓ ≥ 1

3.1

On each angular momentum sector ℓ ≥ 0, the sharp relativistic Hardy constant of |p| against |x|−1
in R3 is the Mellin minimum [9, 18]
2
Γ ℓ+2
2
cℓ = 2
2 .
Γ ℓ+1
2
In particular, c0 = 2/π, while for every ℓ ≥ 1, cℓ ≥ c1 = 2 Γ(3/2)2 /Γ(1)2 = π/2. Writing
κ⊥ := 1 − c0 /c1 = 1 − 4/π 2 ≈ 0.594715, we obtain on L2⊥ (B1 ) the exact subcritical operator
domination
4
π (ℓ≥1)
(ℓ≥1)
(ℓ≥1)
(ℓ≥1)
HB1
= κ⊥ |p|B1 + 2 |p| −
≥ κ⊥ |p|B1 .
(21)
π
2|x| B1
By the Berezin–Li–Yau inequality on B1 [6, Prop. 4.3] and the Berezin–Lieb (Jensen) trace inequality
for the convex function E 7→ e−tE applied to PB1 (κ⊥ |p|)PB1 , for every Λ ≥ 0 and t > 0,
1
⊥
Λ4 =: CBLY
Λ4 ,
18πκ3⊥
Z
(ℓ≥1)
4
|B1 |
−tHB
⊥ −3
1
e−tκ⊥ |ξ| dξ =
TrL2 (B1 ) e
≤
t−3 =: Chk
t ,
3
⊥
(2π) R3
3πκ3⊥
(ℓ≥1)

TrL2 (B1 ) HB1
⊥

− Λ − ≤ TrL2 (B1 ) κ⊥ |p|B1 − Λ − ≤


(22)
(23)

⊥
⊥ = 24C ⊥
where CBLY
≤ 0.08407181 and Chk
BLY ≤ 2.01772329.

3.2

Exact radial ground-state representation and closed-form Barta floor

For radial functions u(x) = v(|x|)/|x| supported in B1 , the Frank–Lieb–Seiringer ground-state
representation [7, Prop. 4.1] states
(ℓ=0)

u, HB1

u =


1
2π 2

ZZ

|v(|x|) − v(|y|)|2 dx dy
.
|x − y|4
|x| |y|
R3 ×R3

Splitting R3 × R3 into B1 × B1 plus the two equal exterior cross regions B1 × B1c and B1c × B1 , we
write x = rωx , y = sωy (r, s > 0, ωx , ωy ∈ S 2 ) and evaluate the elementary spherical and exterior
radial integrals explicitly:
µ=1
dµ
1
4π
=
2π
=
,
2
2
2
2
2
2
2rs(r + s − 2rsµ) µ=−1
(r − s2 )2
−1 (r + s − 2rsµ)
(24)

s=∞
1
1
= − 2
=
(0 < r < 1).
(25)
2(s − r2 ) s=1
2(1 − r2 )

dωy
= 2π
4
S 2 |rωx − sωy |

Z

Z ∞
1

s ds
(s2 − r2 )2

Z 1


8


Integrating (24) over ωx ∈ S 2 contributes a further factor of 4π; multiplying by the prefactor 2π1 2
R
1 4π·4π
and dividing by the radial L2 (B1 ) normalization ∥u∥2L2 (B1 ) = 4π 01 |v(r)|2 dr produces 4π
· 2π2 = π2
(ℓ=0)

1
2
on the B1 × B1 integral and 2 · π2 · 2(1−r
2 ) = π(1−r 2 ) on the two equal cross regions. Thus HB1
unitarily equivalent to the quadratic form on L2 ((0, 1), dr):

Q0 [v] =

2
π

Z 1Z 1
0

|v(r)−v(s)|2

0

rs
2
dr ds +
2
2
2
(r − s )
π

Z 1
0

r |v(r)|2
dr,
1 − r2

∥v∥2L2 (0,1) =

Z 1

is

|v(r)|2 dr.

0

(26)

(0)

Proposition
Barta lower bound on λ1 ). For any positive h ∈ C 2 (0, 1) satisfying
√ 3.1 (Closed-form
−
h(r) = O( 1 − r) as r → 1 and h(r) = Θ(1) as r → 0+ ,
1 h(r) − h(s)
2r
4r
|v(r)| Wh (r) dr,
Wh (r) :=
s ds. (27)
Q0 [v] ≥
+
P.
V.
2
2 2
π(1 − r2 ) πh(r)
0
0 (r − s )
√
√

3 2
For the explicit three-term trial function h(r) := 1 − r 1 − 19
r − 50
r , writing u = 1 − r ∈ (0, 1),
50
√
a = 2 − u2 > 1, and P (u) := 50 h(1 − u2 )/u = (1 + u2 )(28 − 3u2 ), the effective potential evaluates
in closed elementary form:

Z 1

Z

2

2(35 + 7u + 37u2 + 12u3 − 3u4 )
u(1 + u)P (u)
28 + 75u2 − 15u4 1 + u 118 − 15u2 − 15u4
a+1
+
ln
−
a ln
,
2u2 P (u)
1−u
2u(2 − u2 )P (u)
a−1

π Wh (1 − u2 ) =

(28)

and satisfies Wh (r) ≥ λ1 := 1119
2000 = 0.5595 for all r ∈ (0, 1). Consequently, the lowest eigenvalue of
(ℓ=0)

HB1

(0)

satisfies λ1 ≥ 1119
2000 = 0.5595.

Proof. Since {0} has zero H 1/2 -capacity in R3 , Cc∞ (0, 1) is a form core for Q0 [7, Lemma 9.1]. Take
v ∈ Cc∞ (0, 1) and set ψ := v/h ∈ Cc∞ (0, 1). For every δ > 0, expanding |h(r)ψ(r) − h(s)ψ(s)|2 =
h(r)h(s)|ψ(r) − ψ(s)|2 + h(r)(h(r) − h(s))|ψ(r)|2 + h(s)(h(s) − h(r))|ψ(s)|2 on the regularized domain
{|r − s| > δ}, dropping the nonnegative kinetic term in ψ, and applying (r, s)-symmetry gives
2
π

ZZ

rs
4
|v(r) − v(s)|
dr ds ≥
2 − s2 )2
(r
π
|r−s|>δ
2

Z 1
0

r |v(r)|2
h(r)

!

h(r) − h(s)
s ds dr.
2
2 2
|r−s|>δ (r − s )

Z

Because h ∈ C 2 (0, 1) and supp v is compact in (0, 1), the inner integral converges uniformly on supp v
as δ → 0+ to its principal value; passing to the limit by dominated convergence (and monotone
convergence on the left-hand side) yields (27), which extends to the full form domain by density.
Substituting s = 1 − w2 (w ∈ [0, 1], s ds = −2w(1 − w2 ) dw) transforms the principal-value integral
into
Ih (1 − u ) = P. V.
2

Z 1
0

h(1 − u2 ) − h(1 − w2 )
2w(1 − w2 )
dw,
w−u
(w − u)(w + u)2 (w − a)2 (w + a)2

where the quotient (h(1 − u2 ) − h(1 − w2 ))/(w − u) is a polynomial of degree 4 in w. Exact
partial fraction decomposition at the four poles w ∈ {u, −u, a, −a} (with a > 1 outside [0, 1]) and
reduction modulo a2 = 2 − u2 eliminates the u−2 boundary pole identically, yields zero coefficient
for ln((1 − u2 )/(2 − u2 )), pairs ln((1 − u)/u) and ln((1 + u)/u) with opposite coefficients into
ln((1 + u)/(1 − u)), and gives (28) (independently verified in SymPy and test_06 to 10−11 against
Gauss–Legendre P.V. quadrature).
1119
To certify Wh (1−u2 ) ≥ 2000
across the entire continuum u ∈ (0, 1) without endpoint singularities:
1
1. Near u = 0 (r → 1): On u ∈ (0, 50
], rewriting uπWh (1 − u2 ) uses the strictly increasing quotient
1
1+u
51
2
u ln 1−u ∈ [2, 50 ln 49 ]; interval evaluation yields uπWh (1 − u ) > 0.87, hence Wh > 13.8 >
0.5595.

9


1 4
2. Interior u ∈ [ 50
, 5 ]: Adaptive 35-digit mpmath.iv bisection certifies Wh (1 − u2 ) ≥ 0.55950005
on every subinterval.
9
3. Near u = 1 (r → 0): Writing r = 1 − u2 ∈ [0, 25
] (< 1/e), we decompose the two logarithms as

c1 (u) ln

 1
1+u
a+1
− c2 (u)a ln
= c1 (u) − c2 (u)a ln + 2c1 (u) ln(1 + u) − 2c2 (u)a ln(a + 1).
1−u
a−1
r

Rationalizing the numerator of c1 (u) − c2 (u)a invokes the exact algebraic cancellation (Lean
Theorem 17)
2

2

28 + 75(1 − r) − 15(1 − r)2 (1 + r) − 118 − 15(1 − r) − 15(1 − r)2 (1 − r)
= 2r (88 − 15r2 )2 + (45r)2 − 90(88 − 15r2 ) ,


which extracts an exact factor of r multiplying ln(1/r). Since r 7→ r ln(1/r) is strictly increasing
on [0, 9/25] ⊂ [0, 1/e], adaptive 35-digit mpmath.iv bisection across [ 45 , 1] (total 7 117 intervals
1119
across (0, 1)) certifies inf u∈(0,1) Wh (1 − u2 ) ≥ 0.5595000525 ≥ 2000
(Figure 1b).

3.3

Zero-discretization odd-extension trace deflation and proof of Theorem 1.2

Substitute r = e−t (t ∈ (0, ∞)) and w(t) = v(e−t ) in (26). Then ∥v∥2L2 (0,1) =
Q0 [w] =

1
2π

Z ∞Z ∞
0

0

|w(t) − w(τ )|2
2
dt dτ +
2
π
sinh (t − τ )

Z ∞
0

R∞
0

|w(t)|2 e−t dt and

|w(t)|2
dt.
e2t − 1

(29)

1
2
Because 0∞ sinh−2 (t + τ ) dτ = coth t − 1 = e2t2−1 , the boundary term equals 2π
(0,∞)2 (|w(t)| +
|w(τ )|2 ) sinh−2 (t + τ ) dt dτ . Let wodd (t) := sgn(t) w(|t|) be the odd extension to R. Using |w(t) +
w(τ )|2 ≤ 2(|w(t)|2 + |w(τ )|2 ) (Lean Theorem 18), we obtain

RR

R

1
4π

ZZ

1
|wodd (t) − wodd (τ )|2
dt dτ =
2
2
2π
sinh (t − τ )
R

|w(t) − w(τ )|2
dt dτ
2
(0,∞)2 sinh (t − τ )
ZZ
1
|w(t) + w(τ )|2
+
dt dτ ≤ 2 Q0 [w].
2π (0,∞)2 sinh2 (t + τ )
ZZ

bsin (k) =
On odd functions, the Fourier transform is the sine transform w
1 R 1−cos(ks)
πk
2
and π R sinh2 s ds = k coth( 2 ) − π =: m(k). Hence

Q0 [w] ≥

1
2

Z ∞
0

p

2/π 0∞ w(t) sin(kt) dt,
R

bsin (k)|2 dk.
m(k) |w

(30)

For completeness, notice also that for the even extension, the positive-semidefinite expansion
P
−2n(t+τ ) yields the exact representation
sinh−2 (t + τ ) = 4 ∞
n=1 ne
Q0 [w] =

Z ∞
0

bcos (k)|2 dk +
m(k) |w

∞
4 X
n
π n=1

Z ∞

2

w(t)e−2nt dt .

0
(0)

(0)

By Birman–Schwinger duality applied to (30), the eigenvalues 0 < λ1 ≤ λ2 ≤ . . . of
(ℓ=0)
(0)
HB1
satisfy λj ≥ (2µj (B))−1 for every j ≥ 1, where µ1 (B) ≥ µ2 (B) ≥ · · · > 0 are the
eigenvalues
of the positive Hilbert–Schmidt
operator B = AA∗ on L2 (R+ , dk) with A(k, t) =
p
R ∞ −t
−1/2
−t/2
2/π m(k)
sin(kt)e
. Evaluating 0 e sin(kt) sin(qt) dt = (1+(k−q)22kq
yields the
)(1+(k+q)2 )
closed-form positive kernel
B(k, q) =

4
kq
p
,
π m(k)m(q) (1 + (k − q)2 )(1 + (k + q)2 )
10

k, q > 0.

(31)


Lemma 3.2 (Zero-discretization trace deflation on B). The Hilbert–Schmidt operator B in (31)
satisfies
Tr(B 2 ) ≤ 2.199506,
µ1 (B) ≥ 1.372213,
(ℓ=0)

and therefore the excited radial eigenvalues of HB1
S2,≥2 :=

∞
X

1

(0) 2
j=2 (λj )

≤ 4 Tr(B 2 ) − µ1 (B)2


obey

≤ 1.266148,

(0)

λ2

−1/2

≥ S2,≥2 ≥ 0.888705. (32)

2
2 −1
2
Proof. From the partial-fraction expansion m(k)/k 2 = π4 ∞
j=1 (k + 4j ) , the ratio k /m(k) is
strictly increasing on [0, ∞) with limk→0+ k 2 /m(k) = π6 . Moreover, k 2 /m(k) ≤ k + π6 for all k ≥ 0:
2
k
6
k2
2
for k ≥ 1 > π3 , coth( πk
2 ) > 1 implies k /m(k) < k−2/π = k + π k−2/π ≤ k + π ; for k ∈ [0, 1], applying
(1 + x)−1 ≥ 1 − x (x ≥ 0) termwise to the partial-fraction series yields

P

∞
∞
4X
4X
m(k)
1
1

≥
=
2
k
π j=1 4j 2 1 + k 2 /(4j 2 )
π j=1 4j 2

k2
1− 2
4j

!

π2
1 − k2
60

π
=
6

!

2
6/π
−2 = π 2 and P∞ j −4 = π 4 ), whence k2 ≤
≤ π6 + k since (1 − π60 k 2 )( π6 +
j=1
6
90
m(k)
1−π 2 k2 /60

2
π
k − π60RR
k 2 ≥ 0 on [0, 1].
k) − π6 = k 1 − 10
RR
Splitting Tr(B 2 ) = [0,K]2 B(k, q)2 dk dq + max(k,q)≥K B(k, q)2 dk dq at K = 30, we bound

(using

P∞

j=1 j

the interior over a 380 × 380 non-uniformR grid in
35-digit mpmath.iv (≤ 2.174644). For the tail
R
6
1
max(k, q) ≥ K = 30, symmetry gives ≤ 2 K∞ dk 0∞ dq B(k, q)2 . Setting εK := πK
= 5π
, we have
6
2
2
k /m(k) ≤ (1 + εK )k for k ≥ K and q /m(q)
≤ q + π for all q > 0. Partitioning q ∈ (0, ∞) into
R
the four intervals [0, 34 k], [ 34 k, 45 k] (using R (1 + u2 )−2 du = π2 and (k + q)4 ≥ ( 74 k)4 ), [ 54 k, 2k], and
[2k, ∞) gives the explicit closed-form tail bound
ZZ

B(k, q)2 dk dq ≤
max(k,q)≥K

32
cii,3
cii,4
ci + ciii + civ
(1 + εK )
+
+
2
2
π
K
2K
4K 4


≤ 0.024862,

(33)

192(2+εK )
768
where ci = 192( 34 + εK ), cii,3 = 160π
, and civ = 1+ε24K /2 . Adding the box
2401 , cii,4 = 2401 , ciii =
(9/4)4
and tail bounds proves Tr(B 2 ) ≤ 2.199506.
For µ1 (B), choose the explicit trial function u1 (k) := (1 + 2k)e−2k , whose exact L2 (R+ ) norm
is ∥u1 ∥22 = 58 (Lean Theorems 19–20). Since B(k, q) > 0, dropping max(k, q) > 5 only decreases
R
the numerator, and using the exact bin antiderivative kkab u1 (k) dk = (1 + ka )e−2ka − (1 + kb )e−2kb
across a 410 × 410 grid in 35-digit mpmath.iv certifies µ1 (B) ≥ 85 ⟨u1 , Bu1 ⟩ ≥ 1.372213. Since
P∞
2
2
2
j=2 µj (B) = Tr(B ) − µ1 (B) , multiplying by 4 yields (32).

Proof of Theorem 1.2. Write λ1 = 1119
2000 , λ2 = 0.888705, and S 2 = 1.266148.
(ℓ=0)

Non-magnetic constant M0 . By (20) and (22), it suffices to prove Tr(HB1

− Λ)− ≤ 25627λ3 Λ4 for
1

all Λ > 0. For Λ ≤ λ1 , the trace is 0. For Λ ∈ (λ1 , λ2 ], only j = 1 can contribute, and the exact
SOS identity 27Λ4 − 256x3 (Λ − x) = (4x − 3Λ)2 (16x2 + 8xΛ + 3Λ2 ) ≥ 0 (Lean Theorems 10–11)
(0)
gives (Λ − λ1 )+ /Λ4 ≤ 25627λ3 ≤ 0.60217612. For Λ ≥ λ2 ,
1

(ℓ=0)

maxx∈[λ2 ,Λ] x2 (Λ − x)
Tr(HB1 − Λ)−
Λ − λ1
≤
+
S
.
2
Λ4
Λ4
Λ4
On [λ2 , 32 λ2 ], x 7→ x2 (Λ − x) is decreasing on [ 23 Λ, Λ] ⊃ [λ2 , Λ], so the maximum occurs at x = λ2 ;

2Λ−(λ1 +λ2 )
≤ 16(λ 27+λ )3 ≤ 0.5554 < 0.6021 (using the exact SOS
Λ4
1
2
factorization 27Λ4 − 16c3 (2Λ − c) = (3Λ − 2c)2 (3Λ2 + 4cΛ + 4c2 ) ≥ 0, Lean Theorems 14–15 and 21).

since S 2 λ22 = 1, the sum reduces to

4 3
On [ 32 λ2 , ∞), the maximum of x2 (Λ − x) is 27
Λ (Lean Theorems 12–13), and both (Λ − λ1 )/Λ4
4
(since 32 λ2 > 43 λ1 ) and 27
S 2 /Λ are strictly decreasing, attaining their maximum ≤ 0.386 < 0.6021
3
⊥
at Λ = 2 λ2 . Adding CBLY ≤ 0.08407181 yields M0 ≤ 0.68624792 ≤ 0.686248.

11


Magnetic constant MA via direct heat-kernel minimization. By the heat-kernel diamagnetic inequality
A
−tHB
−tHB1
1 ≤ Tr 2
TrL2 (B1 ) e
[6, Lemma 4.1] and the elementary bound (x)− ≤ e−x−1 , for every
L (B1 ) e
Λ > 0 and every t > 0,
etΛ
TrL2 (B1 ) e−tHB1
te Λ4
!
⊥
etΛ
Chk
−tλ1
2 −tx 
e
≤
+ S 2 sup x e
+ 3 ,
te Λ4
t
x≥λ2

Λ−4 TrL2 (B1 ) HBA1 − Λ − ≤


(34)

where supx≥λ2 x2 e−tx = λ22 e−tλ2 for t ≥ 2/λ2 and e24t2 for t ≤ 2/λ2 . Notice that for e−tλ1 alone,
inf t>0 (te)−1 et(Λ−λ1 ) = (Λ − λ1 )+ , completely avoiding the 6(e/4)3 loss of [6, Lemma 4.2] on the
dominant radial ground state. We bound (34) over all Λ > 0:
3

7
• For Λ ∈ (0, 20
], choosing t = 4/Λ ≥ 80/7 > 2/λ2 gives e4 Λ−3 e−4λ1 /Λ + S 2 λ22 Λ−3 e−4λ2 /Λ +

7
⊥
Chk /64 . Since Λ 7→ Λ−3 e−4c/Λ is strictly increasing on (0, 43 c] and 20
< 43 λ1 < 43 λ2 , evaluating
7
at Λ = 20
yields ≤ 0.358567.


3

⊥ /64], strictly decreasing in Λ and
• For Λ ≥ 6, choosing t = 4/Λ yields e4 [Λ−3 + S 2 /(4e2 Λ) + Chk
bounded at Λ = 6 by ≤ 0.217407.
7
• On [ 20
, 6], we partition into 1 200 uniform subintervals [Λlo , Λhi ]. On each subinterval we fix a
single positive rational ti > 0 and evaluate (34) in outward-rounded 35-digit mpmath.iv over
the interval Λ ∈ [Λlo , Λhi ], which uniformly bounds the Λ-dependent prefactor by eti Λhi /(ti e Λ4lo )
across the entire subinterval (certify_cycle6.py, Block 2c). This certifies MA ≤ 0.89240720 ≤
0.892408.

4

Critical-Charge Stability at Zα = 2/π

We now prove Theorem 1.3. By (p + A)2 + m2 ≥ |p + A| and the convexity reduction of [3, 6],
it suffices to set m = 0 and Z1 = · · · = ZK = z := 2/(πα). Let Dk := 12 minl̸=k |Rk − Rl | be half
the nearest-neighbor distance of nucleus k, so that the open balls BDk (Rk ) are pairwise disjoint
and BDk (Rk ) ⊂ Γk := {x ∈ R3 : |x − Rk | < |x − Rl | ∀ l ̸= k}. Fixing λ ∈ (0, 1), define the
Lieb–Yau one-body potential W = G + F on each Voronoi cell Γk by G(x) = z |x − Rk |−1 and
F (x) = Dk−1 F̃ (|x − Rk |/Dk ), where
p



 2(1 − t2 ) −1 ,
F̃ (t) =

 √
1 −1

2z + 2 t

0 < t ≤ λ,
,

(35)

t > λ.

On
√ the outer
p part {x ∈ Γk : |x − Rk | > λDk }, substituting z = 2/(πα) gives αz = 2/π and
α 2z = 2 α/π, so the total scaled potential simplifies to a pure Coulomb tail
cout (α)
,
αW (x) =
|x − Rk |

2
cout (α) :=
+2
π

r

α α
+ .
π
2

(36)

By the Lieb–Yau pointwise electrostatic inequality [14, Sect. III, Step A] (restated verbatim in [6,
Sect. 5, Eq. (5.1)]), for any choice of λ ∈ (0, 1) the many-body Coulomb potential satisfies
VN,K (x1 , . . . , xN ; R1 , . . . , RK ) ≥ −

N
X
i=1

W (xi ) +

K
z2 X
D−1
8 k=1 k

pointwise on R3N (our choice λ = 19
20 = 0.95 ∈ (0, 1) is directly analogous to λ = 0.97 in [6, Sect. 5]).
Consequently, HN,K (A) ≥ 0 follows from the one-body trace inequality
Tr γ(|p + A| − αW ) ≥ −

K
K
z2α X
1 X
Dk−1 = − 2
D−1
8 k=1
2π α k=1 k

12

∀ 0 ≤ γ ≤ q.

(37)


To make our constants completely self-contained, we introduce an explicit trigonometric partition
1
7
3
of unity with exact rational parameters rin = 10
, rout = 10
(σ = 1 − rout = 10
, transition width
19
w = 35 ), λ = 20
, and trivial short-range weight h ≡ 1:
χ1 (r) := cos ϕ(r),

χ0 (r) := sin ϕ(r),

ϕ(r) :=

π
r − rin
, 0, 1 .
clip
2
rout − rin


(38)

Then χ20 +χ21 ≡ 1, supp χ1 ⊂ Brout , supp χ0 ⊂ {|x| ≥ rin }, and the localization kernel in [6, Thm. 3.1]
simplifies to
2 sin2 12 (ϕ(|x|) − ϕ(|y|))
(χ0 (x) − χ0 (y))2 + (χ1 (x) − χ1 (y))2
L(x, y) =
=
.
2π 2 |x − y|4
π 2 |x − y|4


Decomposing L R= L1 + L0 with L1 (x, y) := L(x, y)1B1 (x)1B1 (y)1Bσ (x − y), we set Ω := 12 Tr((L0 )2 ),
θ(x) := 1B1 (x) B1 ∩Bσ (x) L(x, y) dy, and Uε∗ (x) := ε1Brout (x) + θ(x). Note that supp Uε∗ ⊂ B1 , so
for each nucleus k = 1, . . . , K the rescaled functions χj,k (x) := χj ((x − Rk )/Dk ) (j ∈ {0, 1})
∗ (x) := D −1 U ∗ ((x − R )/D ) satisfy supp χ
and potentials Uk,ε
k
k
1,k ⊂ Brout Dk (Rk ) ⊂ BDk (Rk ) and
ε
k
∗
supp Uk,ε ⊂ BDk (Rk ) ⊂ Γk , which are pairwise disjoint across k = 1, . . . , K.
Proposition 4.1 (Iterated one-center magnetic localization and K-nucleus bookkeeping). Let
0 < rin < rout < λ < 1, σ = 1 − rout , and ε > 0. Suppose Theorem 1.2 holds with constant Mball
(MA for arbitrary A, M0 for A = 0) and the relativistic Lieb–Thirring inequality holds with constant
mag
Lrel
1,3,1/2 (L1,3,1/2 for arbitrary A, L1,3,1/2 for A = 0). Define
!

C := rout
J :=

α
2 ) + ε + sup θ(x) ,
2(1 − rout
|x|≤rout

Lrel
1,3,1/2


4π

Z 1
rin

Ã :=

Ω Mball C 4
+
,
ε
rout

2
4
r2 πr
+ αF̃ (r) + Uε∗ (r) dr + 3π cout (α)4


(39)
(40)

.

Then for every density matrix 0 ≤ γ ≤ q on L2 (R3 ; Cq ),
Tr γ(|p + A| − αW ) ≥ −q Ã + J

K
X

Dk−1 .

(41)

k=1

Consequently, (37)—and hence stability HN,K (A) ≥ 0—holds whenever
qα Ã + J


≤

1
.
2π 2

(42)

Proof. We peel off the K nuclear cores recursively. Set γ0 := γ and, for k = 1, . . . , K, define
γk := χ0,k γk−1 χ0,k and ηk := χ1,k γk−1 χ1,k . Because 0 ≤ χ0,k , χ1,k ≤ 1, induction gives 0 ≤ γk ≤ q
and 0 ≤ ηk ≤ q for all k. By the one-center magnetic localization theorem [6, Thm. 3.2]—which
holds for any ε > 0, any σ ∈ (0, 1), any Lipschitz partition χ20 + χ21 ≡ 1 with supp χ1 ⊂ B1−σ , and
any positive function h on B1 , in particular h ≡ 1—scaled by Dk around Rk , the kinetic energy at
step k satisfies
∗
Tr γk−1 |p + A| ≥ Tr ηk |p + A| + Tr γk |p + A| − Tr γk−1 Uk,ε
−


qΩ
.
εDk

(43)

Indeed, in [6, Thm. 3.2], the short-range localization error L1k has L1 integral bounded by θk (x) =
Dk−1 θ((x − Rk )/Dk ) (using h ≡ 1), while the long-range Hilbert–Schmidt error L0k is bounded via
Cauchy–Schwarz and Young’s inequality by εDk−1 1Brout D (Rk ) + qΩ/(εDk ) (noting that every pair
k
(x, y) in the support of L0k has at least one point in Brout Dk (Rk ), since χ0,k and χ1,k are constant
outside Brout Dk (Rk )).
∗ , . . . , U∗
Next, observe how the potential αW and the accumulated localization errors U1,ε
k,ε
interact across the pairwise disjoint balls BDj (Rj ) ⊂ Γj :
13


∗ ⊂ B (R ) is disjoint from supp χ
1. For j < k, supp Uj,ε
j
Dj
1,k ⊂ Brout Dk (Rk ), so χ0,k = 1 on
∗
∗
∗
∗ ) = 0.
supp Uj,ε , and therefore Tr(γk−1 Uj,ε ) = Tr(γk Uj,ε ) while Tr(ηk Uj,ε

2. Similarly, at step k, splitting γk−1 = χ20,k γk−1 + χ21,k γk−1 in the trace against any multiplication
operator V gives Tr(γk−1 V ) = Tr(γk V ) + Tr(ηk V ).
3. Since γk−1 is already supported outside j<k Brin Dj (Rj ) (as χ0,j = 0 on Brin Dj (Rj ) and all
χ0,m commute as real multiplication operators), iterating (43) from k = 1 to K yields, with
S
γ̃ := γK (0 ≤ γ̃ ≤ q, supp γ̃ ⊂ R3 \ K
k=1 Brin Dk (Rk )),
S

Tr γ(|p + A| − αW ) ≥

K 
X

∗
Tr ηk |p + A| − αW − Uk,ε
−


k=1


+ Tr γ̃ |p + A| −

K
X

qΩ
εDk


(44)

∗ 
1Γk \Brin D (Rk ) αW + Uk,ε
k


.

k=1

We now bound the two parts of (44) separately:
7
• Inner balls Brout Dk (Rk ): Because supp ηk ⊂ Brout Dk (Rk ) and rout = 10
< 19
20 = λ, every x ∈
α
α
Brout Dk (Rk ) lies in the inner branch of (35), where αF (x) = 2Dk (1−(|x−R
2 ≤ 2(1−r 2 )D .
k |/Dk ) )
out

−1
2
∗ (x) ≤ (ε + sup
Since αG(x) = π|x−R
and Uk,ε
|y|≤rout θ(y))Dk , we have
k|
∗
αW (x) + Uk,ε
(x) ≤

C
2
+
π|x − Rk | rout Dk

k

∀ x ∈ Brout Dk (Rk ),

with C as in (39). Applying Theorem 1.2 on BR (Rk ) with R = rout Dk and Λ = C/R (and
0 ≤ ηk ≤ q) gives
∗ 
Tr ηk |p + A| − αW − Uk,ε
−

qΩ
≥ −q
εDk

Mball C 4 Ω
+
Dk−1 = −q Ã Dk−1 .
rout
ε
!

• Outer residual trace: Applying the relativistic Lieb–Thirring inequality (Theorem 1.1 for
arbitrary A, or [8, Thm. 2] / [1, Cor. 1.5] for A = 0) with q spin states to the second line of
(44) gives
Tr γ̃(· · · ) ≥ −q Lrel
1,3,1/2

K Z
X

4

k=1 Γk \Brin Dk (Rk )

∗
αW (x) + Uk,ε
(x)

dx.

Decompose Γk \ Brin Dk (Rk ) into the spherical annulus BDk (Rk ) \ Brin Dk (Rk ) and the outer
Voronoi region
Γk \ BDk (Rk ). On the annulus, rescaling x = Rk + Dk y (r = |y| ∈ [rin , 1]) yields
R
2
Dk−1 · 4π r1in r2 [ πr
+ αF̃ (r) + Uε∗ (r)]4 dr (where Uε∗ (r) = ε + θ(r) on [rin , rout ], Uε∗ (r) = θ(r)
∗
on (rout , 1], and F̃ switches branches at r = λ = 19
20 ). On Γk \ BDk (Rk ), we have Uk,ε ≡ 0
and |x − Rk | > Dk > λDk , so (36) gives αW (x) = cout (α)|x − Rk |−1 . Since Γk lies inside the
half-space {(x − Rk ) · êk ≤ Dk } defined by the bisector plane to the nearest neighbor, integrating
|x − Rk |−4 over {|y| > Dk , y · êk ≤ Dk } yields (cf. [15, Eq. (4.6)])
Z
Γk \BDk (Rk )

|x − Rk |−4 dx ≤ 2π

Z ∞

dr
2
Dk r

Z Dk /r
−1

dµ = 2π

Z ∞
Dk

1
Dk
+ 3
r2
r

Combining the annulus and outer Voronoi contributions produces −qJ
(40).
Summing both parts proves (41); comparing against − 2π12 α

14


dr = 3πDk−1 .

−1
k=1 Dk with J as in

PK

−1
k=1 Dk in (37) gives (42).

PK


Lemma 4.2 (Explicit radial integral formulas for Ω and θ). For the radial trigonometric partition
(38) with 0 < rin < rout < 1 and σ = 1 − rout ,
 π/2 − ϕ(r) 
1
16 rout
r
1
r
r sin4
Ω= 2
+
−
+
dr
3π 0
2
4(1 − r)4 5(1 − r)5 4(1 + r)4 5(1 + r)5
ZZ
 ϕ(r) − ϕ(s) 

8
+ 2
rs sin4
1r+s>σ max(|r − s|, σ)−6 − (r + s)−6 dr ds,
3π
2
[0,1]2


Z


(45)

and, for every r ∈ (0, 1),
θ(r) =

2
π

 ϕ(r) − ϕ(s) 
s
1
1
sin2
−
ds.
2
r
2
(r
−
s)
min(r
+
s, σ)2
max(0,r−σ)

Z min(1,r+σ)


(46)

Proof. Fix x ∈ R3 with |x| = r > 0, write y = sωy (sp> 0, ωy ∈ S 2 ), and change the polar angle
µ = x̂ · ω̂y ∈ [−1, 1] to the distance u := |x − y| = r2 + s2 − 2rsµ ∈ [|r − s|, r + s], for which
du
dωy = 2π dµ = 2πu
rs .
1. Formula for θ(r): On B1 ∩ Bσ (x), the radial range is s ∈ [max(0, r − σ), min(1, r + σ)] and u
runs over [|r − s|, min(r + s, σ)]. Thus
dωy
2π
=
4
|x
−
y|
rs
|y|=s, |x−y|<σ

Z

Z min(r+s,σ)
|r−s|

du
π
1
1
=
−
.
u3
rs (r − s)2 min(r + s, σ)2


Multiplying by s2 ds and the angularly independent factor π22 sin2 ( 21 (ϕ(r) − ϕ(s))) yields (46).
2. Formula for Ω = 12 (L0 (x, y))2 dx dy: Because ϕ(t) = π2 for all t ≥ rout , L(x, y) vanishes
whenever |x|, |y| ≥ rout . Hence the support of L0 splits into the two symmetric exterior cross
regions (Brout × B1c ) ∪ (B1c × Brout ) plus the interior long-range set {(x, y) ∈ B1 × B1 : |x − y| ≥ σ}.
For r < rout and s > 1, ϕ(s) = π2 , u ∈ [s − r, s + r], and
RR

s+r du
dy
2π ∞
π ∞
1
1
=
s ds
=
s
−
ds
8
7
6
r 1
3r 1
(s − r)
(s + r)6
s−r u
|y|>1 |x − y|


π
1
r
1
r
=
+
−
+
,
3r 4(1 − r)4 5(1 − r)5 4(1 + r)4 5(1 + r)5

Z

Z

Z

Z


evaluating the last integral via s = (s ∓ r) ± r. Multiplying by 12 · 2 (two symmetric cross
regions), 4πr2 dr, and ( π22 )2 sin4 ( π/2−ϕ(r)
) produces the first line of (45). On B1 × B1 with
2
|x − y| ≥ σ (nonempty iff r + s > σ), u ∈ [max(|r − s|, σ), r + s] gives
dωy
2π
=
8
|x
−
y|
rs
|y|=s, |x−y|≥σ

Z

Z r+s


du
π
=
max(|r − s|, σ)−6 − (r + s)−6 ;
7
3rs
max(|r−s|,σ) u

multiplying by 12 · 4πr2 dr · s2 ds · π44 sin4 ( ϕ(r)−ϕ(s)
) yields the second line of (45).
2
Near r = 0 (r ∈ [0, 0.05]), ϕ(r) = 0, the integrand is supported on s ≥ rin = 0.10, and for
1
1
s
1
1
4s2
all 0 ≤ r < s, rs [ (s−r)
2 − min(r+s,σ)2 ] ≤ r [ (s−r)2 − (s+r)2 ] = (s2 −r 2 )2 , removing the 1/r coordinate
singularity completely.
Evaluating Ω (200 exterior + 160 × 160 symmetric interior boxes) and a piecewise-constant
rigorous upper envelope θi ≥ supIi θ across 200 uniform bins of [0, 1] in 35-digit mpmath.iv
(certify_cycle6.py, Block 3) certifies Ω ≤ 0.21659268 and supr≤0.70 θ(r) ≤ 0.52672393.
For the non-magnetic (A = 0) regime, we record explicitly why the peer-reviewed bound [8] (as
well as the recent preprint [1]) applies to the ultra-relativistic operator |p| = (−∆)1/2 in R3 :
• Peer-reviewed baseline [8, Thm. 2]: Frank, Hundertmark, Jex, and Nam prove the fractional
Lieb–Thirring bound for (−∆)σ + V for all d ≥ 1 and σ > 0, explicitly evaluating d = 3, σ = 1/2
cl
3
to K3,1/2 /K3,1/2
≥ 0.826, i.e. L1,3,1/2 /Lcl
1,3,1/2 ≤ (1/0.826) < 1.7745.
15


Table 2: Certified 35-digit mpmath.iv verification of qα(Ã + J) < 2π1 2 ≈ 0.05066059 at Zα = 2/π.
Regime

qα

α

ε

Ã (ub)

J (ub)

qα(Ã + J) (ub)

Magnetic, universal (q ≥ 1)
Magnetic, physical (q = 2)
A = 0, universal ([8], 1.7745 Lcl )
A = 0, physical (q = 2, [8])
A = 0, universal ([1], 1.7518 Lcl )
A = 0, physical (q = 2, [1])

1/27 1/(27q) 19/50 0.812066 0.548624 0.05039592 < 0.05066059
2/53 1/53 19/50 0.794287 0.526249 0.04983151 < 0.05066059
1/25 1/(25q) 2/5 0.746398 0.520001 0.05065591 < 0.05066059
2/49 1/49
2/5 0.730579 0.497622 0.05013058 < 0.05066059
1/25 1/(25q) 2/5 0.746398 0.513349 0.05038983 < 0.05066059
2/49 1/49
2/5 0.730579 0.491256 0.04987076 < 0.05066059

• Preprint refinement [1, Thm. 1.4 and Cor. 1.5]: Carvalho Corso and Ried reformulate the
same fractional variational problem of [8, Thm. 2] as a Hadamard three-lines problem for
1 (γ+2)/2
all d ∈ N, σ > 0, obtaining L1,d,σ /Lcl
(γ − 2)−(γ−4)/2 Mγ with γ = 2 + d/σ; at
1,d,σ ≤ 4 γ
d = 3, σ = 1/2 (γ = 8), Corollary 1.5 explicitly records L1,3,1/2 /Lcl
1,3,1/2 ≤ 1.75177 < 1.7518.
Substituting our certified magnetic constants (Lmag
1,3,1/2 ≤ 0.00813913, MA ≤ 0.89240720) and the nonmagnetic constants (M0 ≤ 0.68624792 with either [8, Thm. 2] 1.7745 Lcl or [1, Cor. 1.5] 1.7518 Lcl )
into Proposition 4.1 yields Table 2, proving Theorem 1.3 (Figure 1c; final rational inequalities
formally checked in Lean Theorems 24–27).

5

Subcritical TFW Stability Breaking αc > 1

In the Lieb–Loss–Siedentop Thomas–Fermi–Weizsäcker theorem [15, Thms. 1–2 and Sect. 5], any
R 4/3
relativistic fermionic kinetic-energy constant Krel satisfying Tr(|p + A|γ) ≥ q −1/3 Krel ργ dx for
0 ≤ γ ≤ q (valid with arbitrary A via Theorem 1.1, or at A = 0 via [8, Thm. 2] or [1, Cor. 1.5]) and
any 3D Lieb–Oxford constant cLO yield stability HN,K (A) ≥ −N m whenever
π
3 CTFW 1/3 2/3
cLO 1/3
1
Z +
q Z
+
q
≤ ,
2
4 Krel
Krel
α
where CTFW := 2 ( π2 )4 IY + 3π
function [15, Eq. (3.3)]


Y (r) =

1/3

(47)

and IY := 4π 01 Y (r)4 r2 dr for the Lieb–Yau localization error
R

2
1 + 3r2
1 − r2
4r
+
ln(1
+
r)
−
ln(1 − r) −
ln r.
2
2
π(1 + r) πr(1 + r )
πr(1 + r )
π(1 + r2 )

For self-containedness, we recall the exact derivation of the 1/Krel dependence in (47) (following [15,
Sects. 4–5]). Setting m = 0, Zk = Z, and µ := π2 Zα ∈ (0, 1), write |p + A| = µ|p + A| + (1 − µ)|p + A|.
P
By the diamagnetic kinetic localization [15, Eq. (3.2) and Sect. 5], µ i |pi + A(xi )| cancels the
nuclear Coulomb singularity
−αZ|xi − Rk |−1 inside each ball BDk (Rk ), leaving the localized error
 π −1
potential Verr (x) := αZ 2 Dk Y (|x − Rk |/Dk )1BD (Rk ) + |x − Rk |−1 1Γk \BD (Rk ) on Γk , whose L4
k

k

−1
4 dx ≤ α4 Z 4 [( π )4 I + 3π]D −1 = 1 α4 Z 4 C 3
norm satisfies Γk Verr
Y
TFW Dk (using the half-space bound
k
2
2
R
−4 dx ≤ 3πD −1 ). Meanwhile, the remaining kinetic energy (1 − µ) Tr(|p + A|γ) plus
Γk \BD |x − Rk |
k

R

k

the Lieb–Oxford indirect-energy bound −αcLO ρ4/3 dx and the Lieb–Yau electrostatic inequality
[15, Eq. (3.11)] yield
R

⟨ψ, HN,K (A)ψ⟩ ≥

K
X

1
Bnet ρ4/3 − Verr ρ dx + αZ 2
Dk−1 ,
3
8
R
k=1

Z

where Bnet := (1 − µ)q −1/3 Krel − αcLO . Minimizing pointwise over ρ ≥ 0 (using minρ≥0 (Bnet ρ4/3 −
−3 4
27
27
3
Verr ρ) = − 256
Bnet
Verr for Bnet > 0) yields HN,K (A) ≥ 0 whenever 256B
· 12 α4 Z 4 CTFW
≤ 81 αZ 2 ,
3
net

i.e. Bnet ≥ 34 αZ 2/3 CTFW . Dividing by αq −1/3 Krel and moving µ/α = π2 Z to the left-hand side
recovers (47) verbatim.
16


Table 3: Certified subcritical TFW stability constants in (47) for q = 2 electrons across peer-reviewed
published baselines and companion refinements.
Kinetic Krel + Lieb–Oxford cLO

Krel (lb)

cLO

a1 (ub)

a2 (ub)

αc (q = 2) (lb) LHS at Z = 66 (ub)

Arb. A (Thm. 1.1b) + LLS22 [11]
Arb. A (Thm. 1.1b) + LO81 [12]
A = 0 (FHJN21 [8]) + LLS22 [11]
A = 0 (CCR24 [1]) + LLS22 [11]

2.348814
2.348814
2.414645
2.425027

1.5765
1.6800
1.5765
1.5765

1.538948
1.538948
1.496993
1.490583

0.671190
0.715255
0.652892
0.650096

1.182528 > 1
1.109675 > 1
1.215669 > 1
1.220898 > 1

136.1845 < 137
136.2400 < 137
135.2982 < 137
135.1627 < 137

Arb. A (Thm. 1.1b) + [4] (ref.)
A = 0 (CCR24 [1]) + [4] (ref.)

2.348814 1.564862 1.538948 0.666235
2.425027 1.564862 1.490583 0.645297

1.191322 > 1
1.229978 > 1

136.1783 < 137
135.1567 < 137

Observe that Y (r) is continuous and bounded on the closed interval [0, 1] (with Y (0+ ) = π4
and Y (1− ) = 1+2πln 2 ). Partitioning [0, 1] into 4 000 subintervals in 35-digit mpmath.iv (handling
the removable r = 0 and r = 1 limits via exact monotone enclosures) certifies IY ≤ 7.646354 and
CTFW ≤ 4.819605.
To separate results depending exclusively on peer-reviewed literature from optional preprint
mag
refinements, Table 3 certifies (47) across all combinations of kinetic constant (K3,1/2
≥ 2.34881482
FHJN21 ≥ (1.7745)−1/3 K cl ≥ 2.414645 from [8, Thm. 2], and
from Theorem 1.1(b), peer-reviewed K3,1/2
CCR24 ≥ (1.7518)−1/3 K cl ≥ 2.425027 from [1, Cor. 1.5]) and 3D Lieb–Oxford constant
preprint K3,1/2
(peer-reviewed cLO ≤ 1.5765 from [11], classical 1.68 from [12], and companion preprint 1.564862
from [4]). Notice that breaking αc (q = 2) > 1 and achieving Z ≤ 66 at α = 1/137 is driven
mag
overwhelmingly by our 3.17× sharper magnetic Lieb–Thirring constant K3,1/2
: it already holds
with the published Lewin–Lieb–Seiringer constant (αc ≥ 1.182528 > 1) and even with the 1981
Lieb–Oxford constant (αc ≥ 1.109675 > 1). This completes the proof of Theorem 1.4 (Figure 1d;
verified rationally in Lean Theorems 28–29).

6

Verification Architecture and Open Problems

Every quantitative constant in Theorems 1.1–1.4 is backed by a three-layer verification pipeline
archived in the companion MIT repository:
https://github.com/lluiseriksson/relativistic-matter-stability-bounds
1. Zero-float 35-digit interval certifier (certify_cycle6.py): Relies strictly on Python Fraction
arithmetic and outward-rounded 35-digit mpmath.iv intervals (AST-audited for zero float()
calls, zero float literals, and zero math, numpy, or scipy imports), writing the JSON certificate
cycle6_certificates.json in ≈ 120 s with SHA-256
15df10a0f5a58dd304fde466cb04f12801e94ca622ba6445b8289d1ebffe7958.

2. Standalone Init-only Lean 4.36.0 formalization (RelativisticStability.lean): Mechanizes
31 theorems under lean -DwarningAsError=true with zero external dependencies (no Mathlib), zero sorryAx, zero Lean.ofReduceBool, and zero Lean.trustCompiler: 19 axiom-free
([]) rational certificates and 12 universal integer SOS/factorization proofs using only standard
Lean axioms (propext, Classical.choice, Quot.sound).
3. Adversarial test suite (test_cycle6.py): 10 independent pytest -v -W error checks rederiving all closed-form integrals in SymPy, cross-checking Barta potentials and localization
integrals via independent Gauss–Legendre quadrature, and running AST/Lean zero-sorry
audits.
Open problems.

Three natural directions remain open:
17


(i) Closing the magnetic–non-magnetic gap in relativistic Lieb–Thirring: Determine whether
P
a multi-exponential completely monotone majorant Ψ(u) =
cj e−aj u combined with an
mag
cl
optimized filter (f, φ) can reduce L1,3,1/2 /L from 1.9279 below 1.80 toward the non-magnetic
Carvalho Corso–Ried benchmark 1.7518.
(ii) Channel-peeled critical ball constants: Decoupling ℓ = 1 explicitly from ℓ ≥ 2 (where c2 = 8/π
≥2
gives κ≥2 = 3/4 and CBLY
≈ 0.0419) and combining with exact rank-K resolvent deflation on
ℓ = 0 should push M0 below 0.63 and MA below 0.75.
(iii) Bridging critical-charge stability toward α ∼ 1: At Zα = 2/π, our bound α ≤ 1/53 (magnetic)
is limited by the one-body electrostatic reduction W = G + F ; combining Theorem 1.2
with a direct Lieb–Oxford exchange-correlation estimate inside the outer Voronoi zone could
substantially raise αc at Zα = 2/π, while in the subcritical regime narrowing the window
[1.2299, 2.7163] for the exact critical fine-structure constant remains open.

A

Verbatim Certified Parameters and Numerical Enclosures

To ensure complete self-contained reproducibility without external lookup, Table 4 lists all exact rational parameters and certified 35-digit mpmath.iv bounds recorded in cycle6_certificates.json.
Table 4: Verbatim exact rational parameters and certified 35-digit mpmath.iv bounds across all
four blocks.
Block Parameter / Quantity

Exact Rational or Certified Bound
1 2
24
36 3
− 12
s − 48
s2 + 11
s ,
φ = 1296
11
11
11
847
0
675
452
113
54
( 113 , 452 , 675 , 54 ), k1 = − 23 , r = 3
a = 33
, cmaj = 166
(24 001 intervals; max ≤ 1.327848)
4
125
194 906 689 634 304
≤
1.92791751,
≤ 0.00813913, ≥ 2.34881482
101 097 007 251 625

R

2
2
2
2

Weight φ(s) on [0, 1]
Filter breakpoints (t1 , t0 , u0 , u1 )
Exponential majorant Ψ(u) = cmaj e−au
mag
mag
cl
Certified Lmag
1,3,1/2 /L , L1,3,1/2 , K3,1/2
√
Barta trial h(r) = 1 − r(1 + c1 r + c2 r2 )
(0)
Trace deflation Tr(B 2 ), µ1 (B), S2,≥2 , λ2
⊥
⊥
, Chk
Angular ℓ ≥ 1 constants CBLY
Certified ball constants M0 , MA

3
c1 = − 19
, c2 = − 50
(7 117 intervals; inf Wh ≥ 1119
)
50
2000
≤ 2.199506, ≥ 1.372213, ≤ 1.266148, ≥ 0.888705
≤ 0.08407181, ≤ 2.01772329
M0 ≤ 0.68624792, MA ≤ 0.89240720 (1 200 Λ-intervals)

3
3
3

Localization (rin , rout , σ, λ)
Certified Ω (Ωext , Ωint ) and supr≤0.70 θ
Critical Zα = 2/π stability (qα; α at q = 2)

1
7
3
( 10
, 10
, 10
, 19
), linear ϕ(r), h ≡ 1
20
Ω ≤ 0.21659268 (0.005246 + 0.211347), sup θ ≤ 0.52672393
1
1
1
1
Mag.: ( 27
; 53
); Non-mag.: ( 25
; 49
)

4
4
4

Certified IY , CTFW , published cLO [11]
IY ≤ 7.646354, CTFW ≤ 4.819605, cLO ≤ 1.5765
1
Subcritical TFW αc (q = 2), Zmax ( 137
) (LLS22) Mag.: ≥ 1.182528, A = 0 (FHJN21): ≥ 1.215669 (Z = 66)
Companion refinement (cLO ≤ 1.564862 [4])
Mag.: ≥ 1.191322, A = 0 (CCR24): ≥ 1.229978 (Z = 66)

1
1
1
1

References
[1] Thiago Carvalho Corso and Tobias Ried. On a variational problem related to the Cwikel–Lieb–
Rozenblum and Lieb–Thirring inequalities. arXiv preprint arXiv:2403.04347, 2024.
[2] Ingrid Daubechies. An uncertainty principle for fermions with generalized kinetic energy.
Communications in Mathematical Physics, 90(4):511–520, 1983.
[3] Ingrid Daubechies and Elliott H. Lieb. One-electron relativistic molecules with Coulomb
interaction. Communications in Mathematical Physics, 90(4):497–510, 1983.
[4] Lluís Eriksson. Signed Debye-screening duality for the Lieb–Oxford inequality: Certified
continuum bounds in 3D and 2D and analytic suboptimality of the Lewin–Lieb–Seiringer
exchange envelope. AIRR Science Preprint ARR-2026-6V6MPEZ1JY8AF888, 2026. https:
//airr.science/papers/ARR-2026-6V6MPEZ1JY8AF888/.
18


[5] Rupert L. Frank. The Lieb–Thirring inequalities: Recent results and open problems. In Nine
Mathematical Challenges: An Elucidation, volume 104 of Proceedings of Symposia in Pure
Mathematics, pages 45–86. American Mathematical Society, 2021.
[6] Rupert L. Frank, Elliott H. Lieb, and Robert Seiringer. Stability of relativistic matter with
magnetic fields for nuclear charges up to the critical value. Communications in Mathematical
Physics, 275(2):479–489, 2007.
[7] Rupert L. Frank, Elliott H. Lieb, and Robert Seiringer. Hardy–Lieb–Thirring inequalities for
fractional Schrödinger operators. Journal of the American Mathematical Society, 21(4):925–950,
2008.
[8] Rupert L. Frank, Dirk Hundertmark, Michal Jex, and Phan Thành Nam. The Lieb–Thirring
inequality revisited. Journal of the European Mathematical Society, 23(8):2583–2600, 2021.
[9] Ira W. Herbst. Spectral theory of the operator (p2 + m2 )1/2 − ze2 /r. Communications in
Mathematical Physics, 53(3):285–294, 1977.
[10] Dirk Hundertmark, Peer Kunstmann, Tobias Ried, and Semjon Vugalter. Cwikel’s bound
reloaded. Inventiones Mathematicae, 231(1):111–167, 2023.
[11] Mathieu Lewin, Elliott H. Lieb, and Robert Seiringer. Improved Lieb–Oxford bound on the
indirect and exchange energies. Letters in Mathematical Physics, 112(5):92, 2022.
[12] Elliott H. Lieb and Stephen Oxford. Improved lower bound on the indirect Coulomb energy.
International Journal of Quantum Chemistry, 19(3):427–439, 1981.
[13] Elliott H. Lieb and Robert Seiringer. The Stability of Matter in Quantum Mechanics. Cambridge
University Press, Cambridge, 2010.
[14] Elliott H. Lieb and Horng-Tzer Yau. The stability and instability of relativistic matter.
Communications in Mathematical Physics, 118(2):177–213, 1988.
[15] Elliott H. Lieb, Michael Loss, and Heinz Siedentop. Stability of relativistic matter via Thomas–
Fermi theory. Helvetica Physica Acta, 69(5–6):974–984, 1996.
[16] Michel Rumin. Balanced distribution-energy inequalities and related entropy bounds. Duke
Mathematical Journal, 160(3):567–597, 2011.
[17] Barry Simon. Kato’s inequality and the comparison of semigroups. Journal of Functional
Analysis, 32(1):97–101, 1979.
[18] Dmitri Yafaev. Sharp constants in the Hardy–Rellich inequalities. Journal of Functional
Analysis, 168(1):121–144, 1999.

19
