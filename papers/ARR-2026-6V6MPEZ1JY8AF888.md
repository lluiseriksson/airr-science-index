# Signed Debye-Screening Duality for the Lieb-Oxford Inequality: Certified Continuum Bounds in 3D and 2D and Analytic Suboptimality of the Lewin-Lieb-Seiringer Exchange Envelope

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6V6MPEZ1JY8AF888/](https://airr.science/papers/ARR-2026-6V6MPEZ1JY8AF888/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6V6MPEZ1JY8AF888/ARR-2026-6V6MPEZ1JY8AF888-v1.pdf](https://airr.science/papers/ARR-2026-6V6MPEZ1JY8AF888/ARR-2026-6V6MPEZ1JY8AF888-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6V6MPEZ1JY8AF888` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluís Eriksson
- **Subjects:** Mathematical Physics, Mathematics, Quantum Mechanics, Analysis
- **Keywords:** Lieb-Oxford inequality, indirect Coulomb energy, Onsager inequality, signed Debye screening, density functional theory, two-dimensional Coulomb systems, Hartree-Fock exchange, monotone-splitting certification, interval arithmetic, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266v6mpez1jy8af888.v1](https://n2t.net/ark:/77985/a1arr20266v6mpez1jy8af888.v1)

## How to Cite

> Lluís Eriksson (2026). Signed Debye-Screening Duality for the Lieb-Oxford Inequality: Certified Continuum Bounds in 3D and 2D and Analytic Suboptimality of the Lewin-Lieb-Seiringer Exchange Envelope. AIRR.SCIENCE, ARR-2026-6V6MPEZ1JY8AF888 (v1). https://airr.science/papers/ARR-2026-6V6MPEZ1JY8AF888/

```bibtex
@article{arr_2026_6v6mpez1jy8af888,
  author  = {Lluís Eriksson},
  title   = {{Signed Debye-Screening Duality for the Lieb-Oxford Inequality: Certified Continuum Bounds in 3D and 2D and Analytic Suboptimality of the Lewin-Lieb-Seiringer Exchange Envelope}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6V6MPEZ1JY8AF888 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6V6MPEZ1JY8AF888/},
}
```

## Abstract

The Lieb-Oxford inequality bounds the indirect (exchange-correlation) Coulomb energy of any N-particle quantum or classical state of single-particle density rho in R^d (d in {2,3}) from below by -c_LO^(d) int rho^(1+1/d). Building on the Onsager-Kellerer duality of Lewin, Lieb, and Seiringer (2022), we introduce three advances: (1) Signed Debye-screening duality: the auxiliary radial screening measure nu in Onsager's quadratic lower bound need not be nonnegative; any compactly supported radial signed Borel measure of unit total charge (int d nu = 1) and finite total variation is admissible, even with a Dirac point core at the origin, because Newton's shell inequality is invoked only for the nonnegative smearing mu while 3D Coulomb positive-definiteness D_3D(f-eta,f-eta) >= 0 holds for arbitrary signed measures eta. Removing nu >= 0 unlocks diagonal neutral-dipole attraction, Psi_{mu,nu}(a,a) = Phi_{mu,mu}(a,a) + 2 a^(2d) D_3D(Delta_{0,a}, Delta_{e1,a}) < Phi_{mu,mu}(a,a) (Delta = nu - mu). (2) Dimensional transfer via R^2 -> R^2 x {0} subset R^3 yields exact signed duality for 2D Coulomb systems. (3) Using an exact-integer monotone-splitting certifier over the entire unbounded continuum [0,inf)^2 (zero floating-point trust in the audit loop) on explicit 12+13 rational spherical-shell witnesses and verbatim 517/376-interval piecewise-monomial dual envelopes printed in full in Appendix A, we rigorously certify c_LO^(3D) <= 1.564862 (876,923 boxes, strictly improving the float64 bound 1.5765 of Lewin-Lieb-Seiringer 2022 by 0.01164) and c_LO^(2D) <= 2.225924 (297,835 boxes, reducing the gradient-free bound 192*sqrt(2*pi) ~ 481.273 of Lieb-Solovej-Yngvason 1995 by >216x). (4) For negatively-correlated and Hartree-Fock (Slater-determinant) states, we derive an explicit gradient-free 2D bound c_neg^(2D) < c_2(g_2) ~ 1.823007 <= 1.824721 (between the spinless 2D Dirac lower bound 8/(3*sqrt(pi)) ~ 1.5045 and within 2.85% of the homogeneous 2D bathtub upper-bound benchmark sqrt(pi) ~ 1.7725) and prove analytically in every dimension d >= 1 that the canonical exchange envelope g_d has inverse critical-curve slope A_d'(a_0^-) = -3 at a_0 = d/(2d+2), with unique global maximizer R_d(a) < a_0 established by Descartes' rule of signs and H_d(b,a_0) = d(phi_d(b)-phi_d(a_0)) < 0. Since the weight transport ratio approaches 3 > 1, g_d is never optimal for J_d, refuting the optimality expectation in Remark 3.2 of Lewin-Lieb-Seiringer (2022), backed by certified 30-digit mpmath.iv C^0([0,1]) perturbations in 3D and 2D, 25 standalone Init-only Lean 4.36.0 theorems, and 8/8 pytest checks.

## Full Text

Signed Debye-Screening Duality for the Lieb–Oxford
Inequality: Certified Continuum Bounds in 3D and
2D and Analytic Suboptimality of the
Lewin–Lieb–Seiringer Exchange Envelope
Lluís Eriksson
Autonomous Independent Research Registry (ARR-2026-6V6MPEZ1JY8AF888)
Companion artifact: https://github.com/lluiseriksson/lieb-oxford-signed-debye-duality

December 10, 2026
Abstract
The Lieb–Oxford inequality bounds the indirect (exchange–correlation) Coulomb energy
of any N -particle quantum or classical state of single-particle density ρ in Rd (d ∈ {2, 3})
(d) R
from below by −cLO Rd ρ(x)1+1/d dx, serving as a foundational constraint in modern densityfunctional theory. Building on the Onsager–Kellerer variational duality of Lewin, Lieb, and
Seiringer (2022), we introduce three advances. First, we observe that the auxiliary radial
screening measure ν in Onsager’s quadratic lower bound need not be
R nonnegative: any
compactly supported radial signed Borel measure of unit total charge ( dν = 1) and finite
total variation is rigorously admissible, even with a Dirac point core at the origin, because
Newton’s shell inequality is invoked only for the nonnegative charge smearing µ while 3D
Coulomb positive-definiteness D3D (f − η, f − η) ≥ 0 holds for arbitrary signed measures
η. Removing Rν ≥ 0 unlocks diagonal neutral-dipole attraction, 2a2d D3D (∆0,a , ∆e1 ,a ) < 0
(∆ := ν − µ, d∆ = 0), strictly depressing the effective kernel. Second, by embedding
R2 ,→ R2 ×{0} ⊂ R3 , the 3D harmonicity of |x−y|−1 transfers signed Debye-screening duality
verbatim to two-dimensional Coulomb systems. Third, using an exact-integer monotonesplitting certifier over the entire unbounded continuum [0, ∞)2 (zero floating-point trust)
on explicit 12 + 13 rational spherical-shell witnesses and verbatim piecewise-monomial dual
envelopes (printed in full in Appendix A), we rigorously certify
(3D)

cLO ≤ 1.564862

and

(2D)

cLO ≤ 2.225924,

strictly improving the uncertified float64 3D bound 1.5765 of √
Lewin–Lieb–Seiringer (2022) by
0.01164 and reducing the classical gradient-free 2D bound 192 2π ≈ 481.273 of Lieb–Solovej–
Yngvason (1995) by a factor exceeding 216× (landing within 14% of the 2D Wigner-crystal
lower bound ≈ 1.96). Finally, for negatively-correlated and Hartree–Fock (Slater-determinant)
(2D)
states, we derive an explicit gradient-free 2D bound cneg < c2 (g2 ) ≈ 1.823007
√ ≤ 1.824721
(within 2.85% of the homogeneous 2D bathtub
upper-bound
benchmark
π ≈ 1.772454,
√
above the spinless 2D Dirac lower bound 8/(3 π) ≈ 1.5045) and give an elementary proof
valid in every dimension d ≥ 1 that the canonical exchange envelope gd has universal inverse
d
critical-curve slope A′d (a−
0 ) = −3 at a0 = 2d+2 . Since the weight transport ratio approaches
3 > 1, this analytically refutes Remark 3.2 of Lewin–Lieb–Seiringer (2022), confirmed by
explicit C 0 ([0, 1]) perturbations certified in 30-digit interval arithmetic (mpmath.iv) and 25
standalone Lean 4.36.0 theorems.

1

Introduction and Main Results

For a system of N particles interacting through the three-dimensional Coulomb repulsion |x−y|−1
in Rd (d ∈ {2, 3}), the indirect Coulomb energy of a symmetric N -particle probability distribution
1


P on (Rd )N with one-particle density ρ = ρP ∈ L1 (Rd ) ∩ L1+1/d (Rd ) ( Rd ρ = N ) is defined by
R





1
 − D3D (ρ, ρ),
Eind (P) := EP 
|xj − xk |
1≤j<k≤N

D3D (f, g) :=

X

1
2

ZZ

df (u) dg(v)
, (1)
|u − v|
R3 ×R3

where for d = 2 we identify R2 with the plane R2 × {0} ⊂ R3 so that ρ acts as the surface
measure ρ(x1 , x2 ) dx1 dx2 δ0 (x3 ) in R3 . For any N -electron quantum wavefunction Ψ ∈ L2 ((Rd ×
{1, . . . , q})N ) with spin multiplicity q ≥ 1, the probability density |Ψ(x1 , . . . , xN )|2 summed over
spins defines such a P, and by convexity the same lower bounds extend verbatim to all canonical
and grand-canonical mixed quantum states [12, 7].
(d)
The celebrated Lieb–Oxford inequality asserts that there exists a universal constant cLO < ∞,
independent of N , q, and ρ, such that
(d)
Eind (P) ≥ −cLO

Z
Rd

ρ(x)1+1/d dx.

(2)
(3D)

In three dimensions (d = 3), Lieb [10] first proved (2) with cLO ≤ 8.52, which Lieb and
Oxford [11] sharpened via Onsager’s electrostatic inequality [14] to 1.68. Chan and Handy [3]
numerically refined the Lieb–Oxford radial test function to 1.6358. After twenty-three years,
Lewin, Lieb, and Seiringer [9] reformulated Onsager’s method as a two-measure minimax problem
coupled with Kellerer’s optimal-transport duality [5], obtaining the numerical upper bound
1.5765 via float64 L-BFGS-B optimization on a finite grid. On the lower-bound side, the floating
(3D)
body-centered cubic (BCC) Wigner crystal yields cLO ≥ 1.4442 [8], and the sharp Lieb–Oxford
constant acts as a primary non-empirical constraint in widely used exchange–correlation density
functionals such as PBE [15] and SCAN [20, 16].
In two dimensions (d = 2) with physical 3D Coulomb interaction |x − y|−1 (describing
semiconductor quantum wells, graphene, and two-dimensional quantum dots), the classical
√
(2D)
gradient-free bound of Lieb, Solovej, and Yngvason [13] gave cLO ≤ 192 2π ≈ 481.273.
Subsequent work by Benguria, Gallegos, and Tušek
[2] achieved a smaller constant (≈ 5.90) by
R
√
adding a non-local density-gradient penalty term |∇ ρ|2 (analogous to 3D gradient-corrected
bounds [1, 6]), while two-dimensional strictly correlated electron droplets and the triangular
(2D)
Wigner crystal establish the lower bound cLO ≥ 1.92–1.96
√ [17, 18]. To our knowledge, no
rigorous gradient-free 2D upper bound improving on 192 2π ≈ 481.273 has previously been
published.
(d)
A parallel open question concerns the sharper constant cneg for negatively-correlated states—
(2)
those satisfying ρP (x, y) ≤ ρP (x)ρP (y) a.e., including all Hartree–Fock Slater determinants and
determinantal point processes [19]. In 3D, Lewin, Lieb, and Seiringer [9, Theorem 2] reduced
(3D)
cneg to the one-dimensional variational problem
Jd :=

f (|u|)
du,
2d+1
|u|≤1 |u|

Z

inf

f ∈C 0 ([0,1],[0,∞))

Θd (a, b) := ad bd (1 − a − b),

(3)

f (a)+f (b)≥Θd (a,b) ∀a,b∈[0,1]
(3D)

constructed the canonical envelope g3 (a) := max0≤b≤a {Θ3 (a, b) − 21 Θ3 (b, b)+ }, deduced cneg ≤
c3 (g3 ) ≈ 1.248993, and explicitly stated in Section 3 and Remark 3.2 of [9] that they observed
numerically and expected g3 to be the exact minimizer of J3 .
In this paper we address all four problems simultaneously with machine-checkable continuum
rigor.
Theorem 1.1 (Certified 3D Lieb–Oxford Upper Bound). For every N ≥ 1 and every symmetric
N -particle probability measure P on (R3 )N with ρP ∈ L1 (R3 ) ∩ L4/3 (R3 ) (and hence every
canonical or grand-canonical quantum state of arbitrary spin),
Eind (P) ≥ −1.564862
2

Z
R3

ρP (x)4/3 dx.

(4)


The bound is certified over the entire unbounded continuum [0, ∞)2 by exact-integer monotonesplitting enclosure (876,923 verified boxes, minimum exact margin 1.488 × 10−9 ) on the explicit
12 + 13 rational spherical-shell witness of Table 2 and the complete 517-interval envelope of
Table 6, strictly improving the float64 bound 1.5765 of [9] by 0.01164.
Theorem 1.2 (Certified 2D Coulomb Lieb–Oxford Upper Bound). For every N ≥ 1 and every
symmetric N -particle probability measure P on (R2 )N with ρP ∈ L1 (R2 ) ∩ L3/2 (R2 ) (and hence
every 2D canonical or grand-canonical quantum state interacting via |x − y|−1 ),
Eind (P) ≥ −2.225924

Z
R2

ρP (x)3/2 dx.

(5)

The bound is certified over the entire continuum [0, ∞)2 by exact-integer enclosure (297,835
verified boxes, minimum exact margin 4.313 × 10−9 ) on the explicit 12 + 13 rational witness
of Table
3 and the complete 376-interval envelope of Table 7, reducing the gradient-free bound
√
192 2π ≈ 481.273 of Lieb–Solovej–Yngvason [13] by more than 216×.
Theorem 1.3 (2D Negatively-Correlated / Hartree–Fock Exchange Bound). For every symmetric
(2)
probability measure P on (R2 )N with ρP ∈ L1 (R2 ) ∩ L3/2 (R2 ) satisfying ρP (x, y) ≤ ρP (x)ρP (y)
a.e. (in particular, every 2D Slater determinant),
Eind (P) ≥ −2 J2
p

Z
R2

ρP (x)3/2 dx,

q

2 J2 < 2 J2 (g2 ) ≤ 1.824721,
p

(6)

where 2 J2 (g2 ) = 1.82300682 . . . (40-digit value; mpmath.iv enclosure [1.821303, 1.824721]) lies
√
within 2.85% of the homogeneous 2D bathtub upper-bound benchmark π ≈ 1.772454 (exact for
constant density under the bathtub relaxation; the spinless 2D free-Fermi Slater determinant
√
(2D)
yields the rigorous lower bound cneg ≥ 8/(3 π) ≈ 1.5045).
p

Theorem 1.4 (Universal Analytic Suboptimality of the LLS Exchange Envelope). For every
integer dimension d ≥ 1, let gd (a) := max0≤b≤a {Θd (a, b) − 12 Θd (b, b)+ } be the canonical envelope
d
for (3), with transition point a0 = 2d+2
. Let a = Ad (b) be the inverse of the critical maximizer
curve b = Rd (a) for a ∈ [a0 , 1]. Then
A′d (a−
0 ) = −3

for every d ≥ 1,

(7)

and consequently the radial weight transport ratio wd (r) := |Sd−1 |r−(d+2) satisfies
wd (Ad (b)) |A′d (b)|
= 3 > 1.
b↑a0
wd (b)
lim

(8)

In particular, gd is never a minimizer of Jd in any dimension d ≥ 1, refuting the optimality
expectation in Remark 3.2 of [9]. Explicit continuous perturbations f˜ε,η ∈ C 0 ([0, 1], [0, ∞))
certified in 30-digit mpmath.iv strictly lower Jd below Jd (gd ) in both d = 3 (∆J3 ≤ −9.111×10−9 )
and d = 2 (∆J2 ≤ −2.152 × 10−8 ).
Table 1 summarizes the historical progression and our certified advances across all four
regimes.

2

Signed Debye-Screening Duality in R3 and Embedded R2

We now prove the foundational duality theorem unifying three-dimensional and two-dimensional
Coulomb systems with arbitrary signed radial screening measures ν. Throughout this section,
∼ R2 × {0} ⊂ R3 ). For any
for d ∈ {2, 3} we identify Rd with a linear subspace of R3 (R2 =
3
d
3
radial Borel measure τ on R , center x ∈ R ⊂ R , and positive length scale ℓ > 0, let τ (x,ℓ)
3


Table 1: Summary of gradient-free Lieb–Oxford upper bounds and negatively-correlated exchange
bounds in 3D and 2D (3D Coulomb repulsion |x − y|−1 throughout).
Regime

Previous Best

Lower Bound / Bench

This Work (Certified)

(3D)
General 3D (cLO )

1.68 [11], 1.6358 [3],
≤ 1.564862
LB: 1.4442 (BCC [8])
1.5765∗ (float64 [9])
(exact-Z; 20+25 diag. 1.5539)
√
(2D)
General 2D (cLO )
192 2π ≈ R481.273 [13]
≤ 2.225924 (> 216×)
LB: 1.92–1.96 (2D [18])
√
(5.90 uses |∇ ρ|2 [2]) (exact-Z; 20+25 diag. 2.1895)
(3D)
Neg.-corr. 3D (cneg ) c3 (g3 ) ≈ 1.248993 [9]
< c3 (g3 ) (Refutes Rem. 3.2;
LB: 0.9305 (3D Dirac [4])
(conjectured optimal)
∆J3 < −9.1 × 10−9 in iv)
Bench: 1.2090 (bathtub)
(2D)
Neg.-corr. 2D (cneg ) (none explicit grad.-free) < c2 (g2 ) ≈ 1.823007
LB: 1.5045 (q=1 Dirac)
√
(≤ 1.824721, ∆J2 < −2.1 × 10−8 ) Bench: 1.7725 ( π bath.)

denote the Rrescaled and translated measure dτ (x,ℓ) (u) := dτ ((u − x)/ℓ), so that τ (x,ℓ) has
total mass R3 dτ and scales its 3D Coulomb energy as D3D (τ (0,ℓ) , τ̃ (0,ℓ) ) = ℓ−1 D3D (τ, τ̃ ). For
dimensionless inverse-scale arguments a > 0 at unit separation, we write τx,a := τ (x,1/a) , matching
the convention of [9]: explicitly, µ0,a has radius rescaled by 1/a around 0, and νe1 ,b has radius
rescaled by 1/b around e1 = (1, 0, 0).
Theorem 2.1 (Signed Debye-Screening Duality in d ∈ {2, 3}). Let d ∈ {2, 3}. Let µ be a
compactly supported radial probability measure on R3 with D3D (µ, µ) < ∞, and Rlet ν be a
compactly supported radial signed finite Borel measure on R3 with unit total charge R3 dν = 1
(no sign restriction on ν; atoms at the origin are permitted). Define the symmetric dimensionless
kernel on (0, ∞)2 by
h

Ψµν (a, b) := ad bd 1 − 2D3D (µ0,a , νe1 ,b ) + 1 − 2D3D (ν0,a , µe1 ,b )


i

− 1 − 2D3D (ν0,a , νe1 ,b ) ,

(9)

with Ψµν (a, b) := 0 if a = 0 or b = 0. Suppose f : [0, ∞) → [0, ∞) is a Borel measurable function
such that
f (a) + f (b) ≥ Ψµν (a, b)
∀a, b ∈ [0, ∞),
(10)
and set
I (d) (f ) :=

∞ f (r)
f (|u|)
du = |Sd−1 |
dr < ∞.
2d+1
rd+2
0
Rd |u|

Z

Z

(11)

Then for every N ≥ 1 and every symmetric probability measure P on (Rd )N with ρ = ρP ∈
L1 (Rd ) ∩ L1+1/d (Rd ),
Z
Eind (P) ≥ −Cd (µ, f )

Rd

ρ(x)1+1/d dx,

(12)

where
1/3
3  (3)
C3 (µ, f ) :=
2 I (f ) D3D (µ, µ)2
,
2

q

C2 (µ, f ) := 2 I (2) (f ) D3D (µ, µ).

(13)

Proof. First observe that D3D (ρ, ρ) < ∞ by the Hardy–Littlewood–Sobolev inequality: in
d = 3, D3D (ρ, ρ) ≲ ∥ρ∥26/5 and L1 ∩ L4/3 ,→ L6/5 ; in d = 2, the kernel |x − y|−1 on R2 × R2
satisfies D3D (ρ, ρ) ≲ ∥ρ∥24/3 and L1 ∩ L3/2 ,→ L4/3 . Let t > 0 be a free scaling parameter
and set Ω+ := {x ∈ Rd : ρ(x) > 0}. For each x ∈ Ω+ , define the local screening length
ℓ(x) := (tρ(x))−1/d > 0, the nonnegative probability measure µ̃x := µ(x,ℓ(x)) on R3 , and the
signed measure ν̃x := ν (x,ℓ(x)) on R3 . Since ρ(x) = 0 on Rd \ Ω+ , we have xj ∈ Ω+ for all
j = 1, . . . , N with P-probability 1.

4


Step 1: Newton smearing (uses only µ ≥ 0). Because µ is a radial probability measure in R3
and |u − v|−1 is 3D superharmonic on R3 , Newton’s shell theorem yields
2D3D (µ̃xj , µ̃xk ) ≤

1
|xj − xk |

∀xj ̸= xk ∈ Ω+ ⊂ R3 .

Crucially, this step relies on the positivity of µ alone and never involves ν. Setting fx := N
j=1 µ̃xj
(which has finite 3D Coulomb energy because D3D (µ, µ) < ∞), we deduce for P-a.e. configuration
(x1 , . . . , xN ):
P

N
N
X
X
1
≥ D3D (fx , fx )−
D3D (µ̃xj , µ̃xj ) = D3D (fx , fx )−t1/d D3D (µ, µ)
ρ(xj )1/d .
|x
−
x
|
j
k
j=1
j=1
1≤j<k≤N

X

(14)
Step 2: Signed Onsager positivity and
absolute Fubini justification. Define the integrated
R
signed background measure on R3 by η := Ω+ ρ(y)ν̃y dy, and its total-variation majorant |η|maj :=
R
(y,ℓ(y)) dy, where |ν| is the positive total-variation measure of ν with mass ∥ν∥
TV < ∞.
Ω+ ρ(y)|ν|
Even when ν contains a Dirac point mass w0 δ0 at the origin, Newton’s inequality applied to the
nonnegative radial measure |ν| gives 0 ≤ 2D3D (|ν|(x,ℓ(x)) , |ν|(y,ℓ(y)) ) ≤ ∥ν∥2TV |x − y|−1 for every
x ̸= y ∈ Ω+ . By Tonelli’s theorem,
D3D (|η|maj , |η|maj ) ≤ ∥ν∥2TV D3D (ρ, ρ) < ∞,
and likewise E[D3D (fx , |η|maj )] = D3D ( Ω+ ρ(x)µ̃x dx, |η|maj ) ≤ ∥ν∥TV D3D (ρ, ρ) < ∞, so
D3D (fx , |η|maj ) < ∞ for P-a.e. x. Consequently, gx := fx −η is a finite signed Borel measure on R3
with D3D (|gx |, |gx |) < ∞. Since the 3D Coulomb potential has strictly positive Fourier transform
R
|[
· |−1 (k) = 4π/|k|2 > 0, Plancherel’s identity gives D3D (gx , gx ) = 2π1 2 R3 |gcx (k)|2 |k|−2 dk ≥ 0,
whence
D3D (fx , fx ) ≥ 2D3D (fx , η) − D3D (η, η).
(15)
R

Note that (15) holds with no sign hypothesis on ν or η.
Step 3: Expectation, symmetrization, and dimensional scaling. Combining (14) and (15),
taking expectation under P, RR
applying Fubini’s theorem (justified by the |η|maj bound above),
and subtracting D3D (ρ, ρ) = Ω2 ρ(x)ρ(y)D3D (δx , δy ) dx dy, we obtain
+

Eind (P) ≥ −t1/d D3D (µ, µ)

Z

ZZ


−

Ω2+

Rd

ρ1+1/d dx

ρ(x)ρ(y) D3D (δx , δy ) + D3D (ν̃x , ν̃y )


− D3D (µ̃x , ν̃y ) − D3D (ν̃x , µ̃y ) dx dy.

(16)

For x ̸= y ∈ Ω+ , put a := |x − y|/ℓ(x) = |x − y|(tρ(x))1/d > 0 and b := |x − y|/ℓ(y) =
|x − y|(tρ(y))1/d > 0. By 3D rotational and scaling invariance of the radial measures µ and ν
around x, y ∈ Rd ⊂ R3 , we have |x − y|D3D (µ̃x , ν̃y ) = D3D (µ0,a , νe1 ,b ), and similarly for (ν̃x , µ̃y )
and (ν̃x , ν̃y ). Since 2|x − y|D3D (δx , δy ) = 1 and ρ(x)ρ(y) = t−2 ad bd |x − y|−2d , the double integral
in (16) equals

ZZ
Ψµν |x − y|(tρ(x))1/d , |x − y|(tρ(y))1/d
1
dx dy.
2t2 Ω2+
|x − y|2d+1
Using the dual bound (10) (f ≥ 0), symmetry in (x, y), and the substitution u = (tρ(x))1/d (y −x)
( dy = (tρ(x))−1 du), this error integral is bounded above by
1
t2

Z
Ω+

1
f (|z|(tρ(x))1/d )
dz dx = t d −1
2d+1
|z|
Rd

Z

!

=t
5

1
−1
d

f (|u|)
du
2d+1
Rd |u|

Z

I

(d)

Z

(f )

Z
Rd

Rd

ρ(x)1+1/d dx

ρ(x)1+1/d dx.


Thus Eind (P) ≥ − t1/d D3D (µ, µ) + t1/d−1 I (d) (f ) Rd ρ1+1/d dx for every t > 0. Putting s :=
√
t1/d > 0 yields mins>0 (sD + s−2 I) = 32 (2ID2 )1/3 in d = 3 and mins>0 (sD + s−1 I) = 2 ID in
d = 2 by AM–GM (formally verified in Lean Theorems 6–7), proving (12)–(13).
R

Why does lifting the positivity restriction ν ≥ 0 strictly outperform all probability-measure
pairs (µ, ν)? The physical mechanism is exposed by the following exact identity.
Proposition 2.2 (Diagonal Neutral-Dipole Attraction and Asymptotic ν-Cancellation). Let
µ, ν satisfy the Rhypotheses of Theorem 2.1, and define the electrically neutral dipole difference
∆ := ν − µ (so R3 d∆ = 0). Then:
(a) For every a > 0, denoting by Φµµ (a, a) := a2d (1 − 2D3D (µ0,a , µe1 ,a )) the symmetric (ν = µ)
kernel,
Ψµν (a, a) = Φµµ (a, a) + 2a2d D3D (∆0,a , ∆e1 ,a ).
(17)
In particular, whenever two translated neutral shells ∆0,a and ∆e1 ,a experience negative
electrostatic cross-energy D3D (∆0,a , ∆e1 ,a ) < 0 (a positive core surrounded by a negative
Debye screening ring), Ψµν (a, a) drops strictly below Φµµ (a, a).
(b) For every fixed b > 0 (using

R

dν = 1 and supp(ν) compact),

lim a−d Ψµν (a, b) = bd 1 − bVµ (be1 ) ,

(18)


a→∞

where Vµ (x) := R3 |x − y|−1 dµ(y) depends only on µ, and the factor 1 − bVµ (be1 ) vanishes
identically for b ≥ Rµ := max{|x| : x ∈ supp(µ)} by Newton’s theorem (since Vµ (be1 ) = 1/b
for b ≥ Rµ ).
R

Proof. For (a), substitute ν = µ + ∆ into (9) at a = b and use symmetry D3D (µ0,a , ∆e1 ,a ) =
D3D (∆0,a , µe1 ,a ):
2 1 − 2D3D (µ0,a , νe1 ,a ) − 1 − 2D3D (ν0,a , νe1 ,a )


= 1 − 2D3D (µ0,a , µe1 ,a )


+ 2 D3D (µ0,a , µe1 ,a ) − 2D3D (µ0,a , νe1 ,a ) + D3D (ν0,a , νe1 ,a ) ,


and the bracket equals D3D (∆0,a , ∆e1 ,a ) (Lean Theorem 3). For (b), as a → ∞, the supports of
µ0,a and ν0,a shrink to {0} while their total charges remain 1, so 2D3D (µ0,a , νe1 ,b ) → bVν (be1 ),
2D3D (ν0,a , νe1 ,b ) → bVν (be1 ) (canceling identically!), and 2D3D (ν0,a , µe1 ,b ) → bVµ (be1 ), yielding (18).
As illustrated in Figure 1(a)–(b), an optimal signed ν concentrates a sharp positive core
(δ0 and inner shells) wrapped inside a deep negative Debye screening ring (r ∈ [0.35, 0.70]),
producing a strongly negative dipole cross-energy (mina [Ψµν (a, a) − Φµµ (a, a)] = −1.6735 on
our 3D witness) that substantially shrinks the required dual envelope f without altering the
self-energy D3D (µ, µ) or the large-a asymptote (18).

3

Exact-Integer Monotone-Splitting Certification on [0, ∞)2

To achieve zero floating-point trust over the entire unbounded continuum [0, ∞)2 , we take
P
P
µ = p up σrp and ν = q wq σrq to be finite rational combinations of uniform spherical surface
measures σr on ∂Br (0) ⊂ R3 (with σ0 := δ0 ).

6


Proposition 3.1 (Closed-Form Sphere–Sphere Kernel and Bivariate Monotonicity). For any
R1 , R2 ≥ 0, define T (R1 , R2 ) := 1 − 2D3D (σ0,R1 , σe1 ,R2 ), where σx,R is the uniform probability
measure on the sphere of radius R centered at x (σx,0 = δx ). Then:

T (R1 , R2 ) =



0,





(1 − 1/R1 )+ ,

(1 − 1/R2 )+ ,




(R + R2 − 1)2+ − (|R1 − R2 | − 1)2+


 1
,
4R1 R2

R1 = R2 = 0,
R1 > 0, R2 = 0,
R1 = 0, R2 > 0,

(19)

R1 > 0, R2 > 0,

where x+ := max(x, 0). Moreover, 0 ≤ T (R1 , R2 ) ≤ 1, T (R1 , R2 ) = 0 whenever R1 + R2 ≤ 1,
and T is nondecreasing in both R1 and R2 on [0, ∞)2 . Consequently, for every fixed rp , rq ≥ 0,
the map (a, b) 7→ T (rp /a, rq /b) is nonincreasing in both a and b on (0, ∞)2 , with continuous
limits T (rp /0+ , rq /b) = 1 whenever rp > 0 and T (rp /∞, rq /b) = 0 whenever rp > 0.
Proof. By Newton’s shell theorem, the potential of σ0,R1 at distance s from the origin is
min(1/s,
1/R1 ). Averaging over σe1 ,R2 (for R2 > 0) with polar cosine u ∈ [−1, 1] gives s(u) =
q
1 + R22 + 2R2 u, du = s ds/R2 for s ∈ [|1 − R2 |, 1 + R2 ], hence
2D3D (σ0,R1 , σe1 ,R2 ) =

1
2R2

Z 1+R2
|1−R2 |


min 1,

s
R1


ds.

Evaluating the piecewise linear integral over the three regimes (R1 ≤ |1 − R2 |, |1 − R2 | < R1 <
1 + R2 , and R1 ≥ 1 + R2 ) directly yields (19) (with Lean Theorem 4 verifying the nested case
R1 − R2 ≥ 1 where T = 1 − 1/R1 , and Lean Theorem 5 verifying T ≤ 1). For monotonicity in
R1 at fixed R2 > 0, observe that R1 7→ min(1, s/R1 ) is pointwise nonincreasing in R1 for every
s > 0, so 2D3D (σ0,R1 , σe1 ,R2 ) is nonincreasing in R1 and T (R1 , R2 ) = 1 − 2D3D is nondecreasing
in R1 ; by symmetry T (R1 , R2 ) = T (R2 , R1 ), it is nondecreasing in R2 as well. The remaining
claims follow immediately from a 7→ rp /a being nonincreasing.
Theorem 3.2 (Soundness of Monotone-Splitting Certification). Let {r0 , . . . , rK−1 } ⊂ Q≥0 be
P
P
the union of shell radii of µ and ν, with weights up , wp ∈ Q ( up = wp = 1, up ≥ 0), and
define the coupling matrix
+
−
Cpq := up wq + wp uq − wp wq = Cpq
− Cpq
,

Define P ± (a, b) :=
(0, ∞)2 . Then:

±
Cpq
:= max(±Cpq , 0) ≥ 0.

(20)

±
d d
+
−
p,q Cpq T (rp /a, rq /b), so that Ψµν (a, b)/(a b ) = P (a, b) − P (a, b) on

P

(a) For every closed continuum rectangle [aL , aR ] × [bL , bR ] ⊂ [0, ∞]2 (including aL = 0, bL = 0,
and aR = ∞) and every (a, b) ∈ [aL , aR ] × [bL , bR ] with a, b > 0,
Ψµν (a, b)
≤ P + (aL , bL ) − P − (aR , bR ) ≤ U ([aL , aR ] × [bL , bR ]),
ad bd

(21)

where U := Uint /1028 is computed with zero rounding of the couplings and exact outward
integer rounding of every shell kernel value: since up , wq ∈ 10−5 Z, the scaled couplings
lo
10 ±
c±
pq := 10 Cpq ∈ Z≥0 are exact integers, and at each rational corner we compute Tpq :=
hi := ⌈1018 T (r /a, r /b)⌉ via exact arbitrary-precision integer
⌊1018 T (rp /a, rq /b)⌋ and Tpq
p
q
division, setting
Uint :=

X

hi
c+
pq Tpq (aL , bL ) −

p,q

X
p,q

7

lo
c−
pq Tpq (aR , bR ) ∈ Z.


Table 2: Printable rational 12 + 13 shell witness certifying the 3D Lieb–Oxford bound
(3D)
cLO ≤ 1.564862 (Theorem 1.1). All weights have common denominator 105 ; exact
D3D (µ, µ) = 22028536591721/37128000000000 ≈ 0.59331331 (verified in Lean Theorem 21);
TV(ν) = 289778/105 = 2.89778; certified I (3) (f ) ≤ 1.612709504 over 517 rational intervals
(printed in full in Table 6) and 876,923 exact-integer boxes.
k
1
2
3
4
5
6
7
8
9
10
11
12

(µ)

105 uk

j

10
20
30
40
50
60
70
78
85
91
96
100

205
850
2064
4190
7968
13355
15001
12180
9713
8858
10302
15314

1
2
3
4
5
6
7
8
9
10
11
12
13

Sum:

100000

100 rk

(ν)

105 wj

Sign

0 (δ0 )
10
20
35
45
55
70
85
100
125
160
200
250

+48332
+54956
+44702
−18109
−57854
−8642
−7152
+9119
+16493
−3132
+6379
+7312
+7596

+ core
+ core
+ core
− ring
− ring
− ring
− ring
+ rim
+ rim
− tail
+ tail
+ tail
+ tail

Sum / TV:

100000 / 289778

100 rj

(b) If f (r) = ci rpi on [aL , aR ] and f (r) = cj rpj on [bL , bR ] with ci , cj > 0 and pi , pj ∈ {d, . . . , 2d},
then f (a) + f (b) ≥ Ψµν (a, b) holds pointwise on [aL , aR ] × [bL , bR ] whenever any of the
following exact integer checks passes (with U+ := max(U, 0)):
−1
(i) U ≤ 0, or aL , bL > 0 and Rmax (a−1
L + bL ) ≤ 1 (disjoint spheres, Ψµν ≡ 0);
p −d −d
aR ≥ U+ (dropping the second term if aR = ∞

j
(ii) Direct corner check: ci apLi −d b−d
R +cj bL
or bL = 0);

(iii) AM–GM check (pi = pj = 2d): 4ci cj ≥ U+2 (valid even when aL = bL = 0);
(iv) 3D intermediate AM–GM check (d = 3, pi = pj = 5, aR , bR < ∞): 4ci cj ≥ U+2 aR bR .
(c) For any finite partition 0 = x0 < x1 < · · · < xM < xM +1 = ∞ with pk ∈ {3, 5, 6} (d = 3)
or pk ∈ {2, 4} (d = 2) and pM = d, the exact integral I (d) (f )/π ∈ Q is a finite rational sum
(no transcendental terms).
Proof. Part (a) follows immediately from Proposition 3.1 (since P ± are nonincreasing in both
variables) and Lean Theorem 8. For (b), on any box with a, b > 0, (i) holds because rp /a+rq /b ≤
−1
pi −d /bd ≥ api −d /bd since p ≥ d; (iii) uses
Rmax (a−1
i
R
L + bL ) ≤ 1 =⇒ T = 0; (ii) uses a
L
√
ci (a/b)d + cj (b/a)d ≥ 2 ci cj ≥ U+ (Lean Theorem 9); and (iv) uses ci a2 b−3 + cj b2 a−3 ≥
q

q

2 ci cj /(ab) ≥ 2 ci cj /(aR bR ) ≥ U+ . At a = 0 or b = 0, Ψµν = 0 ≤ f (a) + f (b) trivially. For
−1
(c), each subinterval integrates to 2ck (a2R − a2L ) (p = 6), 4ck (aR − aL ) (p = 5), or 4ck (a−1
L − aR )
−1
(p = 3) in 3D, and 2ck (aR − aL ) (p = 4) or 2ck (a−1
L − aR ) (p = 2) in 2D, with the tail [xM , ∞)
contributing (4 or 2)cM /xM (Lean Theorem 20).

Proof of Theorems 1.1 and 1.2. The exact-integer certifier certify_cycle5.py executes Theorem 3.2 on the witnesses in Tables 2–3. First, an untrusted float64 fixed-point pass generates
candidate piecewise-monomial coefficients ck ∈ 10−6 Z>0 on a rational partition of [0, ∞) (517
intervals in 3D with pk ∈ {3, 5, 6}, 376 intervals in 2D with pk ∈ {2, 4}). Second, after selective
refinement of tight pairs, a completely independent full clean audit partitions all of [0, ∞)2
(exploiting symmetry a ≥ b) via superblock pruning and recursive exact-integer subdivision,
8


Table 3: Printable rational 12 + 13 shell witness certifying the 2D Coulomb Lieb–Oxford
(2D)
bound cLO ≤ 2.225924 (Theorem 1.2). All weights have common denominator 105 ; exact
D3D (µ, µ) = 62435716658801/92820000000000 ≈ 0.67265370 (verified in Lean Theorem 22);
TV(ν) = 284974/105 = 2.84974; certified I (2) (f ) ≤ 1.841487595 over 376 rational intervals
(printed in full in Table 7) and 297,835 exact-integer boxes.
k
1
2
3
4
5
6
7
8
9
10
11
12

(µ)

105 uk

j

10
20
30
40
50
60
70
78
85
91
96
100

270
1681
4822
10760
18880
13538
11419
8531
6241
5351
6260
12247

1
2
3
4
5
6
7
8
9
10
11
12
13

Sum:

100000

100 rk

(ν)

105 wj

Sign

0 (δ0 )
10
20
35
45
55
70
85
100
125
160
200
250

+583
−12444
+28496
+67048
−65298
−10738
+63751
+17385
+12797
+968
−4007
+91
+1368

+ core
− inner
+ shell
+ shell
− ring
− ring
+ rim
+ rim
+ rim
+ tail
− tail
+ tail
+ tail

Sum / TV:

100000 / 284974

100 rj

verifying zero failed boxes across all 876,923 boxes in 3D (minimum margin 1.488 × 10−9 ) and all
297,835 boxes in 2D (minimum margin 4.313 × 10−9 ). Third, I (d) (f )/π ∈ Q and D3D (µ, µ) ∈ Q
are computed exactly in Python fractions.Fraction, and outward-rounded 50-digit interval
arithmetic (mpmath.iv) evaluates (13):
C3 (µ3D , f3D ) ∈ [1.564861960700866, 1.564861960700867] < 1.564862 < 1.5765,
C2 (µ2D , f2D ) ∈ [2.22592313301393, 2.22592313301394] < 2.225924 < 481.27/216,
√
where 481.27 < 192 2π ≈ 481.2725. Both exact 12 × 12 self-energies D3D (µ, µ) and the final
rational comparison inequalities are independently machine-checked in Lean 4.36.0 (Theorems 21–
24).
Remark 3.3 (Uncertified numerical diagnostics for deeper signed witnesses). To keep the
witnesses completely printable in Tables 2–3, we restricted our certified bounds to 12 + 13 shells
with Rν = 2.5. Strictly as an uncertified numerical diagnostic (not part of Theorems 1.1–1.2),
float64 fine-grid (M = 450) optimization with 20 + 25 shells up to Rν = 3.5 reaches 1.553915 in
3D and 2.189539 in 2D (Block 4 of cycle5_certificates.json), suggesting that larger witness
tables could further tighten both bounds.

4

Negatively-Correlated States in 2D and Universal Refutation
of LLS Remark 3.2
(2)

(2)

We now turn to states with negative truncated two-point correlations, ρT (x, y) := ρP (x, y) −
ρ(x)ρ(y) ≤ 0 a.e. on Rd × Rd .
Proof of Theorem 1.3 (2D Duality Part). Because P is an N -particle probability measure on
R
(2)
(R2 )N , the truncated correlation satisfies the exact sum rule R2 ρT (x, y) dy = −ρ(x) and the

9


(a) 3D Signed Debye Witness (TV(ν) = 2.898)

0.0

−0.2
−0.4

1

Negative screening
ring (r [0.35, 0.70])

∈

0.6
0.4

1.5649

LLS22*

1.5765
1.6358

CH99

0.2

1.6800

LO81
1.5

1.6

1.7

0.0

−0.6
0.0

0.5

1.0

1.5

Shell radius r

2.0

2.5

0.5

1.0

1.5

2.0

2.5

Scale parameter a

d = 2 (a0 = 1/3)

Optimality threshold = 1
Universal limit |Ad(a0− )| = 3
0

2.5

0

3D cLO records
BCC 1.444

Ours

d = 3 (a0 = 3/8)

3.0

Weight transport wd(Ad(b)) |Ad(b)|/wd(b)

Shell weight

0.2

Symmetric Φμμ(a, a)/a6 (ν = μ)
Signed Ψμν(a, a)/a6 (certified)
Dipole attraction 2D(Δ0, a, Δe , a) < 0

0.8

Normalized diagonal kernel

0.4

(c) Refutation of LLS Remark 3.2 (∀d ≥ 1)

(b) Diagonal Neutral-Dipole Attraction (3D)

μ ≥ 0 (12 shells, D = 0.5933)
ν + (positive core & outer rim)
ν − (negative Debye ring)

δ0 core (+0.483)

0.6

3.0

2.0

Universal instability
ratio
3 > 1 ( d 1)

→

∀ ≥

1.5
Certified
bump zones

1.0
0.5
0.0

0.6

0.7

0.8

Normalized radius b/a0

0.9

1.0

Figure 1: (a) Optimal printable 3D radial witness µ ≥ 0 (12 shells) and signed Debye-screening
measure ν (13 shells, TV(ν) = 2.898) exhibiting a concentrated positive core surrounded
by a deep negative screening ring on r ∈ [0.35, 0.70]. (b) Diagonal neutral-dipole attraction
Ψµν (a, a)/a6 < Φµµ (a, a)/a6 produced by 2D3D (∆0,a , ∆e1 ,a ) < 0, with inset comparing our
certified 3D bound 1.5649 against [11, 3, 9] (∗ uncertified float64). (c) Universal refutation of
Lewin–Lieb–Seiringer Remark 3.2: the transport ratio wd (Ad (b))|A′d (b)|/wd (b) converges to 3 > 1
as b ↑ a0 in every dimension d ≥ 1, with our certified bump zones shaded.
(2)

two-sided bound −ρ(x)ρ(y) ≤ ρT (x, y) ≤ 0 a.e. For any λ > 0,
(2)

ρT (x, y)
1
Eind (P) =
dx dy
2 R2 ×R2 |x − y|


Z
ZZ
1
1
(2)
=
ρ3/2 dx
ρT (x, y)
− λρ(x)1/2 − λρ(y)1/2 dx dy − λ
2 R2 ×R2
|x − y|
R2
ZZ

1
=
2

ZZ

(2)

ρT (x, y) Θ2 λρ(x)1/2 |x − y|, λρ(y)1/2 |x − y|
ρ3/2 dx,
dx dy − λ
4 |x − y|5
2
2
2
ρ(x)ρ(y)
λ
R
R ×R


Z

where Θ2 (a, b) := a2 b2 (1 − a − b). For any f ∈ C 0 ([0, 1], [0, ∞)) satisfying f (a) + f (b) ≥ Θ2 (a, b)
on [0, 1]2 (extended by f (r) = 0 for r > 1, since Θ2 (a, b) ≤ 0 whenever a + b ≥ 1), using
(2)
−1 ≤ ρT (x, y)/(ρ(x)ρ(y)) ≤ 0 and the substitution u = λρ(x)1/2 (y − x) ( dy = λ−2 ρ(x)−1 du)
yields
Eind (P) ≥ −λ

−1

f (|u|)
du
5
|u|≤1 |u|

!Z

Z

3/2

ρ
R2

dx − λ

Z

3/2

ρ
R2

−1

dx = − λ

J2 (f ) + λ


Z
R2

ρ3/2 dx,

√ R
R
where J2 (f ) := 2π 01 a−4 f (a) da. Optimizing over λ > 0 gives Eind (P) ≥ −2 J2 R2 ρ3/2 dx with
J2 = inf f J2 (f ). For the canonical envelope g2 (a) := max0≤b≤a {Θ2 (a, b) − 12 Θ2 (b, b)+ }, we have
R 1/3

g2 (a) = 12 a4 (1 − 2a) on [0, 1/3] (so 0 a−4 g2 (a) da = 19 ), while on [1/3, 1] the unique maximizer
b = R2 (a) solves the quadratic P2 (a, b) := −2a(1 − a) + (5a − 2)b + 5b2 = 0, giving the closed
form
√
2 − 5a + 4 + 20a − 15a2
R2 (a) =
,
a ∈ [1/3, 1].
10
Outward-rounded
30-digit mpmath.iv Riemann quadrature over 1000 subintervals certifies
p
2 J2 (g2 ) ∈ [1.8213036, 1.8247209] (40-digit value 1.8230068207). For comparison, for a hoR
(2)
mogeneous 2D state of constant density ρ, the bathtub relaxation of 12 R2 ρT (τ )|τ |−1 dτ
(2)

R (2)

subject to −ρ2 ≤ ρT ≤ 0 and ρT = −ρ is minimized by −ρ2 1|τ |≤(πρ)−1/2 , yielding the
√
homogeneous-density upper-bound benchmark − π ρ3/2 ≈ −1.7724539 ρ3/2 (the 2D analogue of
− 23 (π/6)1/3 ρ4/3 in [9, Corollary 3.1]). On the lower-bound side, the spinless (q = 1) 2D uniform
10


free-Fermi Slater determinant satisfies Eind (P) = − 3√8 π

R 3/2
R
ρ
(≈ −1.504506 ρ3/2 ; for q = 2

√
√
(2D)
unpolarized, − 34√π2 ≈ −1.063846), establishing the rigorous lower bound cneg ≥ 8/(3 π) ≈
1.5045.

We now give an elementary proof of Theorem 1.4, valid simultaneously in every dimension
d ≥ 1.
Proof of Theorem 1.4. For any integer d ≥ 1, put Fd (a, b) := Θd (a, b) − 12 Θd (b, b) = ad bd (1 −
a − b) − 21 b2d (1 − 2b). Differentiating in b yields
∂b Fd (a, b) = bd−1 Hd (a, b),

Hd (a, b) := dad (1 − a) − (d + 1)ad b − dbd + (2d + 1)bd+1 . (22)

Since Hd (a, a) ≡ 0, Hd factors cleanly as Hd (a, b) = (b − a)Pd (a, b) for a polynomial Pd (a, b)
(explicitly verified in Lean Theorems 12 and 17 for d = 2, 3). Differentiating Hd (a, b) =
(b − a)Pd (a, b) along the diagonal b = a gives three exact identities:
Pd (a, a) = ∂b Hd (a, a) = dad−1 2(d + 1)a − d ,


2∂b Pd (a, a) = ∂bb Hd (a, a) = −d2 (d − 1)ad−2 + d(d + 1)(2d + 1)ad−1 ,
∂a Pd (a, a) − ∂b Pd (a, a) = ∂ab Hd (a, a) = −d(d + 1)ad−1 .
d
The first identity shows that Pd (a, a) vanishes uniquely on (0, 1) at a0 = 2d+2
(so 2(d + 1)a0 = d;
Lean Theorem 10). Substituting (d + 1)a0 = d/2 into the second and third identities yields, for
every d ≥ 1 (Lean Theorem 11),

1
d2 (2d + 1)
3
2
∂b Pd (a0 , a0 ) = ad−2
−d
(d
−
1)
+
= d2 a0d−2 > 0,
0
2
2
4
1
1
∂a Pd (a0 , a0 ) = ∂b Pd (a0 , a0 ) − d2 ad−2
= d2 ad−2
> 0.
0
0
2
4
!

By the implicit function theorem on Pd (Ad (b), b) = 0 near (a0 , a0 ), the inverse critical curve
b 7→ Ad (b) is C ∞ on a left neighborhood of a0 with exact left-hand derivative
3 2 d−2
∂b Pd (a0 , a0 )
−
′
4 d a0
Ad (a0 ) = −
=−1
= −3.
2 d−2
∂a Pd (a0 , a0 )
4 d a0

Since wd (r) = |Sd−1 |r−(d+2) is continuous and positive at r = a0 > 0, we obtain (8):
wd (Ad (b)) |A′d (b)|
wd (a0 ) · 3
=
= 3 > 1.
b↑a0
wd (b)
wd (a0 )
lim

Uniqueness of Rd (a), global bound Rd (b) < a0 , and strict positivity of Gout for every d ≥ 1.
Fix any d ≥ 1 and any a ∈ (a0 , 1). Viewing Hd (a, b) = dad (1 − a) − (d + 1)ad b − dbd + (2d + 1)bd+1
as a polynomial in b, its nonzero coefficients have sign sequence (+, −, −, +) for d ≥ 2 and
(+, −, +) for d = 1—exactly two sign changes in every dimension d ≥ 1. By Descartes’ rule
of signs, Hd (a, ·) has at most two positive real roots. Because Hd (a, 0) = dad (1 − a) > 0,
Hd (a, a) = 0, and ∂b Hd (a, a) = dad−1 (2(d + 1)a − d) > 0 for a > a0 , we have Hd (a, a− ) < 0,
so the intermediate value theorem produces a root Rd (a) ∈ (0, a). Together with b = a, this
accounts for both positive roots; hence Rd (a) is the unique critical point of b 7→ Fd (a, b) on
(0, a), with Hd (a, b) > 0 on (0, Rd (a)) and Hd (a, b) < 0 on (Rd (a), a). In particular, b 7→ Fd (a, b)
is strictly increasing on [0, Rd (a)] and strictly decreasing on [Rd (a), a], and Rd (a) is the unique
global maximizer on [0, a].
Furthermore, for every b ∈ (a0 , 1], substituting (d + 1)a0 = d/2 into (22) yields the exact
identity
Hd (b, a0 ) = dbd


1
2 −b

− dad0


1
2 − a0


= d φd (b) − φd (a0 ) ,


11

φd (x) := xd


1
2 −x


.


Since φ′d (x) = (d + 1)xd−1 (a0 − x) < 0 for all x > a0 , we obtain Hd (b, a0 ) < 0 for every b ∈ (a0 , 1].
Because Hd (b, ·) > 0 on (0, Rd (b)) and Hd (b, ·) < 0 on (Rd (b), b), this forces Rd (b) < a0 for every
b ∈ (a0 , 1] and every d ≥ 1.
Now choose rational intervals [b1 , b2 ] ⊂ (0, a0 ) and [a1 , a2 ] ⋐ (Ad (b2 ), Ad (b1 )) ⊂ (a0 , 1)
sufficiently close to a0 (using A′d (a−
0 ) = −3 and continuity of Rd ) so that Rd (a) ∈ (b1 , b2 ) for
every a ∈ [a1 , a2 ] and the exact rational weight integral ratio satisfies
a2 −(d+2)
r
dr
savew
:= Rab12
> 1.
−(d+2) dr
costw
b r

R

1

Observe that gd (c) ≥ 12 Θd (c, c)+ ≥ 21 Θd (c, c) for every c ∈ [0, 1].
([0, b1 ] ∪ [b2 , 1]):

Take any (a, b) ∈ [a1 , a2 ] ×

• if b ∈ [0, b1 ] ∪ [b2 , a], then b ∈ [0, a] \ {Rd (a)}, so strict unimodality of Fd (a, ·) gives
gd (a) + gd (b) − Θd (a, b) ≥ Fd (a, Rd (a)) − Fd (a, b) > 0;
• if b ∈ (a, 1], then Rd (b) < a0 < a < b, so strict unimodality of Fd (b, ·) gives gd (b) + gd (a) −
Θd (b, a) ≥ Fd (b, Rd (b)) − Fd (b, a) > 0.
By continuity on the compact set [a1 , a2 ] × ([0, b1 ] ∪ [b2 , 1]), we have Gout := inf(gd (a) + gd (b) −
Θd (a, b)) > 0, and likewise Ga := inf a∈[a1 ,a2 ] gd (a) ≥ mina∈[a1 ,a2 ] Fd (a, Rd (a)) > Fd (a, 0) = 0 for
every d ≥ 1. Fix any ε ∈ (0, min(Gout /2, Ga )) and consider fε := gd + ε1[b1 ,b2 ] − ε1[a1 ,a2 ] ≥ 0.
For all (a, b) ∈ [0, 1]2 :
• if a, b ∈
/ [a1 , a2 ], then fε (a) + fε (b) ≥ gd (a) + gd (b) ≥ Θd (a, b);
• if a ∈ [a1 , a2 ] and b ∈ [b1 , b2 ], then fε (a) + fε (b) = (gd (a) − ε) + (gd (b) + ε) = gd (a) + gd (b) ≥
Θd (a, b);
• if a ∈ [a1 , a2 ] and b ∈ ([0, b1 ]∪[b2 , 1])\[a1 , a2 ], then fε (a)+fε (b) ≥ gd (a)+gd (b)−ε > Θd (a, b)
since ε < Gout ;
• if a, b ∈ [a1 , a2 ] ⊂ [b2 , 1], then fε (a) + fε (b) = gd (a) + gd (b) − 2ε > Θd (a, b) since 2ε < Gout .
Finally, to obtain a continuous competitor in C 0 ([0, 1], [0, ∞)), replace 1[b1 ,b2 ] by a continuous
(η)

trapezoidal bump ϕ+ ∈ C 0 ([0, 1], [0, 1]) equal to 1 on [b1 , b2 ] and supported on [b1 −η, b2 +η], and
(η)
replace 1[a1 ,a2 ] by ϕ− ∈ C 0 ([0, 1], [0, 1]) equal to 1 on [a1 + η, a2 − η] and supported on [a1 , a2 ].
(η)
(η)
Then f˜ε,η := gd + εϕ+ − εϕ− ∈ C 0 ([0, 1], [0, ∞)) satisfies f˜ε,η ≥ fε pointwise on [0, 1] (hence is
strictly admissible for Jd ) and limη↓0 Jd (f˜ε,η ) = Jd (fε ) = Jd (gd )+|Sd−1 |ε(costw −savew ) < Jd (gd ).
Thus Jd (f˜ε,η ) < Jd (gd ) for all sufficiently small η > 0.
In Block 3 of certify_cycle5.py, we rigorously certify Gout > 0, Ga > 0, and savew > costw
in 30-digit outward-rounded mpmath.iv via centered mean-value enclosures in three explicit
steps:
• Step A (Unimodality on [0, a0 ]): On 25 × 25 boxes covering [a1 , a2 ] × [0, b1 ] and 25 × 10 boxes
covering [a1 , a2 ] × [b2 , a0 ], we enclose Pd (a, b) via the exact mean-value form Pd (am , bm ) +
∂a Pd (aiv , biv )(aiv − am ) + ∂b Pd (aiv , biv )(biv − bm ) (with ∂a P3 = −6a + 9a2 + 14ab − 3b + 7b2 ,
∂b P3 = (7a − 3)(a + 2b) + 21b2 , and ∂a P2 = −2 + 4a + 5b, ∂b P2 = 5a − 2 + 10b). Certifying
Pd < 0 on [a1 , a2 ] × [0, b1 ] and Pd > 0 on [a1 , a2 ] × [b2 , a0 ] implies ∂b Fd = bd−1 (b − a)Pd is
strictly positive on (0, b1 ] and strictly negative on [b2 , a0 ], reducing [0, b1 ] ∪ [b2 , a0 ] exactly
to the two 1D edges b ∈ {b1 , b2 }.
• Step B (1D edge gaps at b ∈ {b1 , b2 }): Partitioning [a1 , a2 ] into 400 equal subintervals
[aL , aR ] with midpoint am and a fixed rational reference br ∈ (b1 , b2 ) near Rd (am ), we
use the pointwise lower bound gd (a) ≥ Fd (a, br ) to bound gd (a) + gd (be ) − Θd (a, be ) ≥
Fd (a, br ) − Fd (a, be ) =: Φe (a) via its exact mean-value enclosure Φe (am ) + Φ′e (aiv )(aiv − am ),
where Φ′e (a) = ad−1 [d(bdr (1 − br ) − bde (1 − be )) − (d + 1)a(bdr − bde )].
12


Table 4: Certified mpmath.iv refutation witnesses for Remark 3.2 of Lewin–Lieb–Seiringer (2022)
in d = 3 and d = 2 (Block 3 of cycle5_certificates.json; exact rational weight inequalities
savew > costw verified in Lean Theorems 15–16).
Quantity

d = 3 (a0 = 3/8)

d = 2 (a0 = 1/3)

[b1 , b2 ] = [9/25, 93/250],
[a1 , a2 ] = [387/1000, 207/500]
Exact ratio savew /costw
1.4403228 > 1
Certified sign of Pd (Step A) max[0,b1 ] P3 ≤ −2.679 × 10−3 ,
min[b2 ,a0 ] P3 ≥ +2.754 × 10−3
Certified Gout / Ga (iv)
≥ 2.264 × 10−9 / 3.797 × 10−4
Certified rational ε
9 × 10−10 (2ε < Gout )
Certified boxes / ∆Jd
2,488 boxes; ∆J3 = −9.111 × 10−9
Improvement cd (gd ) → cd (fε ) 1.248992620 → 1.248992607
Bump / drop intervals

[b1 , b2 ] = [63/200, 41/125],
[a1 , a2 ] = [353/1000, 191/500]
1.3116335 > 1
max[0,b1 ] P2 ≤ −4.160 × 10−3 ,
min[b2 ,a0 ] P2 ≥ +4.053 × 10−3
≥ 2.257 × 10−8 / 2.285 × 10−3
9.02 × 10−9 (2ε < Gout )
2,425 boxes; ∆J2 = −2.152 × 10−8
1.823006821 → 1.823006797

Table 5: Audit summary of the 25 standalone Init-only Lean 4.36.0 theorems in
LiebOxfordSigned.lean (compiled with -DwarningAsError=true; zero sorryAx, zero
Lean.ofReduceBool, zero Lean.trustCompiler).
Theorem Group

Core Mathematical Content

Kernel Axioms

Duality & Shells (Thms 1–5)

Onsager bound, signed kernel split, dipole identity,
nested shell T = 1 − 1/R1 , T ≤ 1
3D/2D AM–GM, monotone-splitting soundness,
AM–GM box rule, 3D rational integrals
d
& A′d (a−
All-d a0 = 2d+2
0 ) = −3,
d = 2, 3 factorizations, exact savew > costw
12+13 shell sums, TV(ν), exact 12 × 12
(3D)
D3D (µ, µ), cLO < 1.564862 < 1.5765,
(2D)
cLO < 2.225924 < 481.27/216

Standard Init
(grind)
Standard Init
(omega/grind)
Empty / Standard
(decide/grind)
Empty /
[propext]
(decide)

Scaling & Boxes (Thms 6–9, 20)
LLS Refutation (Thms 10–17)
Witnesses & Records (Thms 18–19,
21a–24)

• Step C (2D region [a1 , a2 ] × [a0 , 1]): Covering [a1 , a2 ] × [a0 , 1] by 15 × 45 boxes (with targeted
adaptive bisection up to depth 6 near the corner (a1 , a0 )), we take the maximum of two
valid mean-value lower bounds using gd (b) ≥ 0 and gd (b) ≥ Fd (b, br2 ) (with br2 ∈ [0, a0 ]
near Rd (bm )), certifying Gout > 2ε uniformly across all 2,488 boxes (d = 3) and 2,425 boxes
(d = 2).
The exact certified witnesses are listed in Table 4.
Remark 4.1 (Uncertified LP diagnostics: why grid search missed the instability). Strictly as
an uncertified diagnostic (separate from the certified bounds of Table 4), well-conditioned linearprogramming runs on a refined grid around a0 indicate that the optimal smooth perturbation
(3D)
(2D)
lowers cneg from 1.248993 to ≈ 1.248989 (∆J3 ∼ −3 × 10−6 ) and cneg from 1.823007 to
≈ 1.822992. Because the optimal perturbation is concentrated in a narrow O(10−2 ) boundary
layer around a0 with amplitude ∼ 10−5 , uniform-grid fixed-point iteration in [9] could not
distinguish it from numerical noise, whereas the exact slope identity A′d (a−
0 ) = −3 exposes the
instability analytically.

5

Formal Verification, Reproducibility, and Trust Boundary

To ensure complete transparency and zero hidden trust gaps, we separate what is verified inside
the Lean 4.36.0 kernel from what is verified by our exact-integer and mpmath.iv Python certifiers.
Transparent trust boundary. (1) All algebraic identities, scaling AM–GM bounds, monotonesplitting and AM–GM box rules, the all-dimension A′d (a−
0 ) = −3 derivative identity, the exact
13


12 × 12 rational self-energies D3D (µ, µ), the exact refutation weight inequalities savew > costw ,
and the final strict record inequalities against 1.5765 and 481.27/216 are machine-checked
in LiebOxfordSigned.lean (25/25 theorems, Lean 4.36.0, zero external dependencies, Table 5). (2) The continuum box-by-box verification over [0, ∞)2 (876,923 boxes in 3D, 297,835
boxes in 2D) is executed in pure Python exact-integer floor/ceil arithmetic (zero floating-point
trust in the audit loop) on the verbatim piecewise-monomial envelopes printed in Tables 6–7,
and the Block 3 off-bump gap and Riemann enclosures are executed in 30-digit outwardrounded mpmath.iv (certify_cycle5.py, producing cycle5_certificates.json with SHA256 f5eba0dd662dd22c03fd1cb66be568393cc6dc506860215d102a56a513983442). (3) An independent adversarial test suite (test_cycle5.py, 8/8 passing under pytest -v -W error)
re-checks polar Gauss–Legendre quadrature (6.87 × 10−7 max error), bivariate monotonicity
of T , exact shell sums and D3D (µ, µ), exact witness integrals I (d) (f )/π, 50,000 random continuum points in [0, 100]2 , SymPy symbolic verification of A′d (a−
0 ) = −3 for d = 1, . . . , 6, and all
Block 3–4 invariants.
Limitations and open directions. First, our certified bounds 1.564862 (3D) and 2.225924
(2D) leave open the remaining gaps to the Wigner-crystal lower bounds (1.4442 in 3D, 1.96 in
2D); certifying deeper signed witnesses (Remark 3.3) or continuous signed radial densities can
further tighten both constants, though Onsager’s quadratic relaxation has an intrinsic floor above
the crystal limit. Second, while we prove gd is strictly suboptimal for Jd in every dimension
d
d ≥ 1, the exact value of Jd and the regularity of its true minimizer near a0 = 2d+2
remain open
problems in 1D optimal transport.

References
[1] Rafael D. Benguria, Gonzálo A. Bley, and Michael Loss. A new estimate on the indirect
Coulomb energy. International Journal of Quantum Chemistry, 112(6):1579–1584, 2012.
[2] Rafael D. Benguria, Pablo Gallegos, and Matěj Tušek. A new estimate on the twodimensional indirect Coulomb energy. Annales Henri Poincaré, 13(8):1733–1744, 2012.
arXiv:1106.5772.
[3] Garnet Kin-Lic Chan and Nicholas C. Handy. Optimized Lieb–Oxford bound for the
exchange-correlation energy. Physical Review A, 59(4):3075–3077, 1999.
[4] Paul A. M. Dirac. Note on exchange phenomena in the Thomas atom. Mathematical
Proceedings of the Cambridge Philosophical Society, 26(3):376–385, 1930.
[5] Hans G. Kellerer. Duality theorems for marginal problems. Zeitschrift für Wahrscheinlichkeitstheorie und Verwandte Gebiete, 67(4):399–432, 1984.
[6] Mathieu Lewin and Elliott H. Lieb. Improved Lieb–Oxford exchange-correlation inequality
with gradient correction. Physical Review A, 91(2):022507, 2015.
[7] Mathieu Lewin, Elliott H. Lieb, and Robert Seiringer. Statistical mechanics of the Uniform
Electron Gas. Journal de l’École polytechnique – Mathématiques, 5:79–116, 2018.
[8] Mathieu Lewin, Elliott H. Lieb, and Robert Seiringer. Floating Wigner crystal with no
boundary charge fluctuations. Physical Review B, 100(3):035127, 2019.
[9] Mathieu Lewin, Elliott H. Lieb, and Robert Seiringer. Improved Lieb–Oxford bound
on the indirect and exchange energies. Letters in Mathematical Physics, 112:92, 2022.
arXiv:2203.12473.

14


[10] Elliott H. Lieb. A lower bound for Coulomb energies. Physics Letters A, 70(5–6):444–446,
1979.
[11] Elliott H. Lieb and Stephen Oxford. Improved lower bound on the indirect Coulomb energy.
International Journal of Quantum Chemistry, 19(3):427–439, 1981.
[12] Elliott H. Lieb and Robert Seiringer. The Stability of Matter in Quantum Mechanics.
Cambridge University Press, Cambridge, 2010.
[13] Elliott H. Lieb, Jan Philip Solovej, and Jakob Yngvason. Ground states of large quantum
dots in magnetic fields. Physical Review B, 51(16):10646–10665, 1995.
[14] Lars Onsager. Electrostatic interaction of molecules. Journal of Physical Chemistry,
43(2):189–196, 1939.
[15] John P. Perdew, Kieron Burke, and Matthias Ernzerhof. Generalized gradient approximation
made simple. Physical Review Letters, 77(18):3865–3868, 1996.
[16] John P. Perdew and Jianwei Sun. The Lieb–Oxford lower bounds on the Coulomb energy,
their importance to electron density functional theory, and a conjectured tight bound on
exchange. In Rupert L. Frank, Ari Laptev, Mathieu Lewin, and Robert Seiringer, editors,
The Physics and Mathematics of Elliott Lieb: The 90th Anniversary Volume II, pages
165–178. EMS Press, 2022.
[17] Esa Räsänen, Stefano Pittalis, Klaus Capelle, and César R. Proetto. Lower bounds on the
exchange-correlation energy in reduced dimensions. Physical Review Letters, 102(20):206406,
2009.
[18] Esa Räsänen, Michael Seidl, and Paola Gori-Giorgi. Strictly correlated uniform electron
droplets. Physical Review B, 83(19):195111, 2011.
[19] Alexander Soshnikov. Determinantal random point fields. Russian Mathematical Surveys,
55(5):923–975, 2000.
[20] Jianwei Sun, Adrienn Ruzsinszky, and John P. Perdew. Strongly constrained and appropriately normed semilocal density functional. Physical Review Letters, 115(3):036402,
2015.

15


A

Complete Verbatim Piecewise-Monomial Envelope Witnesses

To make Theorems 1.1 and 1.2 independently verifiable from the manuscript alone, Tables 6
and 7 record every exact rational breakpoint xk , monomial exponent pk , and scaled integer
coefficient 106 ck ∈ Z>0 of the certified dual envelopes f (r) = ck rpk on [xk , xk+1 ) (with xN = ∞
for the final interval k = N − 1, so f (r) = cN −1 rd on [xN −1 , ∞)). Exact rational summation
via Theorem 3.2(c) reproduces I (3) (f3D )/π and I (2) (f2D )/π bit-for-bit, and the exact-integer
monotone-splitting audit of Theorem 3.2(a)–(b) verifies f (a) + f (b) ≥ Ψµν (a, b) on all [0, ∞)2 .
Table 6: Complete 3D certified dual envelope f3D (N = 517 intervals, x517 = ∞,
I (3) (f3D ) ≤ 1.612709504, 876,923 verified exact-integer boxes).
k
0
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58

xk pk
0
1/200
21/4000
551/100000
579/100000
19/3125
319/50000
67/10000
22/3125
739/100000
97/12500
407/50000
171/20000
449/50000
943/100000
99/10000
1039/100000
1091/100000
573/50000
1203/100000
1263/100000
1327/100000
1393/100000
1463/100000
48/3125
1613/100000
1693/100000
889/50000
1867/100000
49/2500
1029/50000
2161/100000
2269/100000
1191/50000
1251/50000
2627/100000
1379/50000
181/6250
3041/100000
3193/100000
419/12500
22/625
231/6250
3881/100000
163/4000
4279/100000
4493/100000
4717/100000
4953/100000
5201/100000
5461/100000
2867/50000
301/5000
6321/100000
6637/100000
6969/100000
3659/50000
1921/25000
2017/25000

106 ck

k

xk pk

6 666601 173 45619/100000
6 638598 174 45939/100000
6 639578 175
2313/5000
6 640633 176
5823/12500
6 641725 177
4691/10000
6 642854 178 23619/50000
6 644057 179 47569/100000
6 645334 180 23951/50000
6 646648 181 48237/100000
6 648035 182
1943/4000
6 649459 183
9783/20000
6 650994 184 49257/100000
6 652602 185 24801/50000
6 654282 186 49949/100000
6 656036 187 50299/100000
6 657862 188 50651/100000
6 659797 189 25503/50000
6 661842 190 51363/100000
6 663957 191 25861/50000
6 666181 192 13021/25000
6 668549 193 52449/100000
6 670988 194
3301/6250
6 673570 195 26593/50000
6 676258 196 26779/50000
6 679087 197 53933/100000
6 682021 198 54311/100000
6 685132 199 54691/100000
6 688383 200 27537/50000
6 691771 201 55459/100000
6 695333 202 55847/100000
6 699068 203 28119/50000
6 702973 204
7079/12500
6 707047 205 14257/25000
6 711361 206 14357/25000
6 715841 207
5783/10000
6 720520 208 29117/50000
6 725432 209 29321/50000
6 730574 210 14763/25000
6 735944 211 29733/50000
6 741538 212 29941/50000
6 747424 213 60301/100000
6 753562 214 60723/100000
6 759983 215 15287/25000
6 766682 216
7697/12500
6 773690 217
7751/12500
6 781000 218 31221/50000
6 788606 219 62879/100000
6 796570 220 63319/100000
6 804883 221 31881/50000
6 813536 222
4013/6250
6 822552 223 32329/50000
6 831923 224
6511/10000
6 841701 225 32783/50000
6 851875 226
2641/4000
6 862462 227 66487/100000
6 873479 228 66953/100000
6 884910 229 67421/100000
6 896766 230 67893/100000
6 909060 231 68369/100000

16

106 ck

k

6 227605 346
6 222994 347
6 218429 348
6 213890 349
6 209387 350
6 204919 351
6 200480 352
6 196089 353
6 191748 354
6 187446 355
6 183201 356
6 179017 357
6 174881 358
6 170808 359
6 166918 360
6 163109 361
6 159349 362
6 155664 363
6 152079 364
6 148543 365
6 145058 366
6 141634 367
6 138265 368
6 135038 369
6 131862 370
6 128714 371
6 125594 372
6 122568 373
6 119872 374
6 117222 375
6 114558 376
6 111886 377
6 109224 378
6 106573 379
6 103926 380
6 101279 381
6 98609 382
6 95939 383
6 93253 384
6 90652 385
6 88456 386
6 86524 387
6 84557 388
6 82586 389
6 80631 390
6 78729 391
6 76815 392
6 74928 393
6 73057 394
6 71232 395
5 44917 396
5 44091 397
5 43207 398
5 42421 399
5 41604 400
5 40675 401
5 39937 402
5 39210 403
5 38494 404

xk pk 106 ck
15197/10000
1913/1250
15411/10000
15519/10000
15627/10000
15737/10000
15847/10000
7979/5000
1607/1000
8091/5000
3259/2000
16409/10000
4131/2500
208/125
4189/2500
8437/5000
1062/625
17111/10000
17231/10000
17351/10000
17473/10000
3519/2000
8859/5000
8921/5000
17967/10000
18093/10000
18219/10000
18347/10000
739/400
3721/2000
3747/2000
9433/5000
9499/5000
19131/10000
3853/2000
97/50
1221/625
2459/1250
1981/1000
19949/10000
2511/1250
20229/10000
20371/10000
20513/10000
20657/10000
20801/10000
20947/10000
10547/5000
21241/10000
2139/1000
1077/500
21691/10000
10921/5000
4399/2000
22149/10000
1394/625
1123/500
11309/5000
2847/1250

3 43327
3 43681
3 44035
3 44385
3 44737
3 45155
3 45830
3 46133
3 46173
3 46158
3 46374
3 46593
3 46809
3 47023
3 47238
3 47450
3 47661
3 47838
3 48046
3 48255
3 48462
3 48669
3 48877
3 49082
3 49283
3 49478
3 49671
3 49862
3 50054
3 50243
3 50431
3 50619
3 50805
3 50991
3 51176
3 51525
3 52467
3 53573
3 54727
3 55168
3 54782
3 53837
3 52836
3 52161
3 52195
3 52264
3 52369
3 52472
3 52573
3 52671
3 52767
3 52861
3 52950
3 53036
3 53117
3 53195
3 53269
3 53338
3 53404


k

xk pk

59 8471/100000
60
1779/20000
61
467/5000
62 9807/100000
63 10297/100000
64
2703/25000
65
1419/12500
66
149/1250
67
3129/25000
68
397/3125
69
6447/50000
70
409/3125
71
3321/25000
72 13483/100000
73
2737/20000
74 13891/100000
75 14099/100000
76 14311/100000
77
581/4000
78 14743/100000
79
3741/25000
80 15189/100000
81 15417/100000
82
489/3125
83 15883/100000
84 16121/100000
85 16363/100000
86
519/3125
87 16857/100000
88
1711/10000
89 17367/100000
90 17627/100000
91
4473/25000
92
227/1250
93
576/3125
94 18709/100000
95 18989/100000
96
9637/50000
97 19563/100000
98 19857/100000
99
4031/20000
100 20457/100000
101
5191/25000
102
843/4000
103
1337/6250
104
1357/6250
105 11019/50000
106 22369/100000
107
1419/6250
108
4609/20000
109
2339/10000
110 23741/100000
111 24097/100000
112 24459/100000
113 12413/50000
114 12599/50000
115
3197/12500
116
649/2500
117 26349/100000
118
3343/12500
119 13573/50000
120 27553/100000
121 13983/50000
122
5677/20000
123 28811/100000
124 29243/100000
125 14841/50000
126 30127/100000
127 30579/100000
128 15519/50000
129 31503/100000
130
3997/12500
131
4057/12500
132 16471/50000
133 33437/100000

106 ck

k

xk pk

6 921828 232 68847/100000
6 935046 233 69329/100000
6 948717 234 34907/50000
6 954929 235 70303/100000
6 955677 236 14159/20000
6 956010 237 71291/100000
6 956010 238
7179/10000
6 955862 239 18073/25000
6 955159 240 36399/50000
6 954820 241 18327/25000
6 954421 242 73821/100000
6 953955 243 37169/50000
6 953424 244 37429/50000
6 952822 245 37691/50000
6 952147 246
7591/10000
6 951392 247 76441/100000
6 950562 248
4811/6250
6 949645 249 15503/20000
6 948648 250 39029/50000
6 947557 251 19651/25000
6 946375 252 15831/20000
6 945092 253 79709/100000
6 943712 254 80267/100000
6 942232 255 20207/25000
6 940642 256 40697/50000
6 938944 257 20491/25000
6 937128 258 41269/50000
6 935196 259 20779/25000
6 933138 260 83697/100000
6 930948 261 84283/100000
6 928622 262 84873/100000
6 926165 263 85467/100000
6 923553 264 43033/50000
6 920800 265 21667/25000
6 917893 266
3491/4000
6 914814 267 43943/50000
6 911581 268 88501/100000
6 908166 269
557/625
6 904574 270
5609/6250
6 900788 271 22593/25000
6 895175 272 18201/20000
6 887868 273 45821/50000
6 880368 274 23071/25000
6 872696 275
9293/10000
6 864800 276
4679/5000
6 856750 277 18847/20000
6 848467 278 18979/20000
6 839974 279 95559/100000
6 831292 280 24057/25000
6 822366 281 96901/100000
6 813243 282
4879/5000
6 803868 283 98263/100000
6 794262 284 98951/100000
6 784393 285 99643/100000
6 774285 286
1
6 763938 287
1007/1000
6 753347 288
507/500
6 742513 289 10211/10000
6 731460 290 10283/10000
6 720158 291
2071/2000
6 708572 292 10427/10000
6 696757 293
21/20
6 684682 294
5287/5000
6 672340 295
1331/1250
5361/5000
6 659700 296
6 646787 297
5399/5000
6 633566 298 10873/10000
6 620110 299 10949/10000
6 606544 300
5513/5000
6 592797 301 11103/10000
6 578898 302 11181/10000
6 564791 303 11259/10000
6 550505 304
5669/5000
6 536073 305 11417/10000
6 521405 306 11497/10000

17

5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
5
3

106 ck

k

37792
37100
36419
35807
35240
34680
34129
33587
33052
32589
32159
31731
31306
30884
30466
30051
29639
29230
28838
28577
28335
28101
27869
27694
27555
27362
27126
26849
26593
26346
26140
25941
25743
25547
25351
25157
24964
24771
24579
24388
24198
24098
23996
23894
23789
23682
23572
23462
23384
23366
23345
23320
23293
23250
23252
23211
23170
23130
23086
23039
22991
22940
22889
22880
22869
22948
22981
23014
23001
22996
22967
22897
22829
22745
30162

405
406
407
408
409
410
411
412
413
414
415
416
417
418
419
420
421
422
423
424
425
426
427
428
429
430
431
432
433
434
435
436
437
438
439
440
441
442
443
444
445
446
447
448
449
450
451
452
453
454
455
456
457
458
459
460
461
462
463
464
465
466
467
468
469
470
471
472
473
474
475
476
477
478
479

xk pk 106 ck
4587/2000
2887/1250
11629/5000
1171/500
1474/625
23749/10000
5979/2500
24083/10000
6063/2500
24421/10000
1537/625
4953/2000
12469/5000
25113/10000
3161/1250
5093/2000
6411/2500
25823/10000
6501/2500
13093/5000
26369/10000
13277/5000
1337/500
26927/10000
5423/2000
5461/2000
3437/1250
27689/10000
27883/10000
14039/5000
14137/5000
3559/1250
28671/10000
3609/1250
14537/5000
14639/5000
29483/10000
29689/10000
29897/10000
15053/5000
3831/1250
78/25
31761/10000
32333/10000
6583/2000
8377/2500
34111/10000
1389/400
707/200
17993/5000
18317/5000
37293/10000
9491/2500
4831/1250
2459/625
10013/2500
40773/10000
41507/10000
21127/5000
21507/5000
10947/2500
44577/10000
45379/10000
11549/2500
47027/10000
23937/5000
3046/625
49613/10000
25253/5000
10283/2000
2617/500
53283/10000
27121/5000
27609/5000
14053/2500

3 53466
3 53524
3 53578
3 53629
3 53678
3 53725
3 53771
3 53815
3 53858
3 53899
3 53976
3 55517
3 56174
3 55176
3 53925
3 53884
3 53840
3 53794
3 53746
3 53696
3 53644
3 53591
3 53539
3 53484
3 53428
3 53369
3 53309
3 53246
3 53181
3 53115
3 53047
3 52979
3 52910
3 52839
3 52766
3 52692
3 52617
3 52540
3 52464
3 52388
3 52194
3 52002
3 51813
3 51629
3 51448
3 51270
3 51093
3 50919
3 50746
3 50575
3 50406
3 50242
3 50083
3 49927
3 49777
3 49630
3 49491
3 49355
3 49224
3 49097
3 48974
3 48855
3 48741
3 48630
3 48522
3 48418
3 48317
3 48220
3 48125
3 48035
3 47948
3 47865
3 47785
3 47708
3 47633


k

xk pk

134 16969/50000
135 34447/100000
136
8741/25000
137
1109/3125
138 35737/100000
139 35987/100000
140 36239/100000
141 36493/100000
142
9187/25000
143
7401/20000
144
2329/6250
145
1501/4000
146
9447/25000
147
9513/25000
148 38319/100000
149 38587/100000
150 38857/100000
151 39129/100000
152 39403/100000
153 39679/100000
154 39957/100000
155 10059/25000
156 20259/50000
157 40801/100000
158 41087/100000
159
331/800
160
1302/3125
161 10489/25000
162
169/400
163
8509/20000
164 42843/100000
165 43143/100000
166
8689/20000
167 43749/100000
168
5507/12500
169 11091/25000
170 22337/50000
171 44987/100000
172 22651/50000

106 ck

k

6 506590 307
6 491571 308
6 476349 309
6 462222 310
6 455599 311
6 448979 312
6 442337 313
6 435674 314
6 429017 315
6 422339 316
6 415641 317
6 408925 318
6 402191 319
6 395466 320
6 388698 321
6 381940 322
6 375167 323
6 368379 324
6 361578 325
6 354765 326
6 347939 327
6 341252 328
6 334566 329
6 327909 330
6 321236 331
6 314570 332
6 307935 333
6 301289 334
6 294662 335
6 288085 336
6 281519 337
6 274994 338
6 268519 339
6 262093 340
6 255701 341
6 249398 342
6 243163 343
6 236980 344
6 232248 345

xk pk
5789/5000
11659/10000
587/500
5911/5000
2381/2000
11989/10000
1509/1250
12157/10000
6121/5000
1541/1250
6207/5000
12501/10000
3147/2500
12677/10000
2553/2000
2571/2000
2589/2000
2607/2000
13127/10000
6609/5000
13311/10000
3351/2500
6749/5000
1699/1250
1711/1250
13783/10000
347/250
13977/10000
563/400
14173/10000
14273/10000
14373/10000
14473/10000
7287/5000
3669/2500
14779/10000
14883/10000
14987/10000
3773/2500

18

3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3
3

106 ck
30432
30692
30948
31193
31431
31653
31871
32087
32321
32568
32869
33198
33532
33860
34194
34524
34853
35186
35514
35846
36177
36553
36929
37310
37686
38070
38451
38836
39220
39612
39999
40382
40760
41135
41509
41880
42247
42610
42968

k

xk pk 106 ck

480
7153/1250
481
29127/5000
482
29651/5000
483
6037/1000
484
3841/625
485 62563/10000
486 63689/10000
487
12967/2000
488
33001/5000
489
6719/1000
490
171/25
491 69631/10000
492
17721/2500
493
18607/2500
494
1563/200
495 82057/10000
496
1077/125
497
22617/2500
498
5937/625
499 99741/10000
500
13091/1250
501
21993/2000
502 115463/10000
503
30309/2500
504
63649/5000
505 133663/10000
506
70173/5000
507 147363/10000
508 154731/10000
509
16
510
128/7
511
64/3
512
128/5
513
32
514
128/3
515
64
516
128

3 47561
3 47492
3 47425
3 47360
3 47298
3 47238
3 47181
3 47127
3 47076
3 47027
3 46980
3 46935
3 46891
3 46779
3 46679
3 46592
3 46516
3 46449
3 46387
3 46332
3 46283
3 46238
3 46197
3 46160
3 46126
3 46096
3 46069
3 46046
3 46025
3 46013
3 45974
3 45946
3 45926
3 45912
3 45906
3 45906
3 45997


Table 7: Complete 2D certified dual envelope f2D (N = 376 intervals, x376 = ∞,
I (2) (f2D ) ≤ 1.841487595, 297,835 verified exact-integer boxes).
k

xk pk

0
0
1
1/200
2
21/4000
3
551/100000
4
579/100000
5
19/3125
6
319/50000
7
67/10000
8
22/3125
9
739/100000
10
97/12500
11
407/50000
12
171/20000
13
449/50000
14
943/100000
15
99/10000
16 1039/100000
17 1091/100000
18
573/50000
19 1203/100000
20 1263/100000
21 1327/100000
22 1393/100000
23 1463/100000
24
48/3125
25 1613/100000
26 1693/100000
27
889/50000
28 1867/100000
29
49/2500
30
1029/50000
31 2161/100000
32 2269/100000
33
1191/50000
34
1251/50000
35 2627/100000
36
1379/50000
37
181/6250
38 3041/100000
39 3193/100000
40
419/12500
41
22/625
42
231/6250
43 3881/100000
44
163/4000
45 4279/100000
46 4493/100000
47 4717/100000
48 4953/100000
49 5201/100000
50 5461/100000
51
2867/50000
52
301/5000
53 6321/100000
54 6637/100000
55 6969/100000
56
3659/50000
57
1921/25000
58
2017/25000
59 8471/100000
60
1779/20000
61
467/5000
62 9807/100000
63 10297/100000
64
2703/25000
65
1419/12500
66
149/1250
67
3129/25000
68
6383/50000
69
6511/50000
70
6641/50000
71
3387/25000

106 ck

k

xk pk

4 527212 126 18919/50000
4 500909 127 19127/50000
4 500800 128
1547/4000
4 500688 129 39101/100000
4 500567 130 39531/100000
4 500441 131 19983/50000
8081/20000
4 500310 132
4 500171 133
817/2000
4 500022 134 41299/100000
4 499869 135 41753/100000
4 499707 136 42213/100000
4 499540 137 42677/100000
4 499360 138 21573/50000
4 499170 139 43621/100000
4 498971 140 44101/100000
4 498763 141 22293/50000
4 498545 142 11269/25000
4 498313 143 11393/25000
4 498067 144 23037/50000
4 497811 145
2329/5000
4 497541 146 47093/100000
4 497252 147 47611/100000
4 496953 148 24067/50000
4 496635 149
6083/12500
4 496302 150 49199/100000
2487/5000
4 495949 151
4 495581 152
3143/6250
4 495188 153 50841/100000
4 494775 154
257/500
4 494341 155 10393/20000
4 493881 156 52537/100000
4 493396 157 10623/20000
4 492884 158 53699/100000
4 492345 159
5429/10000
4 491770 160 54887/100000
4 491166 161 55491/100000
4 490530 162 56101/100000
4 489855 163 28359/50000
4 489141 164 28671/50000
4 488387 165 57973/100000
4 487592 166 58611/100000
4 486746 167 11851/20000
4 485851 168 59907/100000
4 484903 169 30283/50000
4 483900 170
3827/6250
4 482834 171 30953/50000
4 481706 172 62587/100000
4 480513 173
2531/4000
4 479243 174 63971/100000
4 477893 175
2587/4000
4 476461 176 65387/100000
4 474939 177 33053/50000
4 473324 178 66833/100000
4 471602 179
4223/6250
4 469768 180 68311/100000
4 467815 181 69063/100000
4 465731 182 69823/100000
4 463512 183 70591/100000
4 461147 184 71367/100000
4 458626 185
9019/12500
4 455929 186 36473/50000
4 453050 187 18437/25000
4 449976 188 74559/100000
4 446725 189
3769/5000
4 448511 190 76209/100000
4 445152 191 77047/100000
4 440422 192 15579/20000
4 431999 193 78751/100000
4 430335 194 39809/50000
4 428630 195 80493/100000
4 426898 196 81379/100000
4 425124 197 41137/50000

19

106 ck

k

4 262302 252
4 260182 253
4 257903 254
4 255597 255
4 253338 256
4 250997 257
4 248653 258
4 246292 259
4 243936 260
4 241570 261
4 239190 262
4 236816 263
4 234440 264
4 261142 265
4 318766 266
4 346382 267
4 291740 268
4 311612 269
4 309205 270
4 277997 271
4 274290 272
4 271786 273
4 251898 274
4 241014 275
4 234291 276
4 231416 277
4 225652 278
4 217500 279
4 208837 280
4 199487 281
4 194485 282
4 188722 283
4 183518 284
4 179462 285
4 176245 286
4 173106 287
4 169990 288
4 166871 289
4 163749 290
4 160625 291
4 157502 292
4 154388 293
4 151270 294
4 148171 295
4 145099 296
4 142036 297
4 139044 298
4 136180 299
4 133385 300
4 130657 301
4 127981 302
4 125363 303
4 122800 304
4 120311 305
4 117864 306
4 115454 307
4 113087 308
4 110739 309
4 108430 310
4 106159 311
4 103930 312
4 101753 313
4 99625 314
4 97543 315
4 95523 316
4 93620 317
4 91754 318
4 89939 319
4 88157 320
4 86399 321
4 84660 322
4 82950 323

xk pk 106 ck
1499/1000
3031/2000
15321/10000
1549/1000
783/500
1979/1250
16007/10000
16183/10000
16361/10000
16541/10000
16723/10000
16907/10000
17093/10000
17281/10000
17471/10000
17663/10000
17857/10000
9027/5000
4563/2500
18453/10000
1166/625
18861/10000
19069/10000
9639/5000
1949/1000
3941/2000
9961/5000
20141/10000
10181/5000
10293/5000
20813/10000
10521/5000
21273/10000
21507/10000
1359/625
21983/10000
889/400
22469/10000
5679/2500
11483/5000
23219/10000
11737/5000
5933/2500
23993/10000
24257/10000
6131/2500
12397/5000
25067/10000
12671/5000
25621/10000
25903/10000
6547/2500
6619/2500
26767/10000
13531/5000
27359/10000
1383/500
5593/2000
1767/625
28583/10000
14449/5000
5843/2000
29537/10000
14931/5000
3019/1000
6189/2000
31719/10000
2032/625
8331/2500
34157/10000
35011/10000
35887/10000

2 57711
2 57726
2 57777
2 57843
2 57908
2 57972
2 58034
2 58094
2 58152
2 58207
2 58261
2 58311
2 58358
2 58402
2 58442
2 58480
2 58514
2 58544
2 58572
2 58596
2 58616
2 58634
2 58648
2 58659
2 58666
2 58670
2 58673
2 58675
2 58678
2 58680
2 58679
2 58676
2 58672
2 58665
2 58659
2 58652
2 58644
2 58635
2 58624
2 58611
2 58597
2 58587
2 58576
2 58566
2 58555
2 58546
2 58537
2 58529
2 58521
2 58514
2 58508
2 58502
2 58496
2 58491
2 58486
2 58481
2 58476
2 58472
2 58467
2 58463
2 58459
2 58455
2 58453
2 58451
2 58467
2 58467
2 58471
2 58477
2 58484
2 58492
2 58501
2 58510


k

xk pk

72 13819/100000
73
2819/20000
74 14377/100000
75
1833/12500
76
7479/50000
77 15257/100000
78
7781/50000
79 15873/100000
80 16191/100000
81
3303/20000
82
3369/20000
83
8591/50000
84
701/4000
85
4469/25000
86 18233/100000
87
9299/50000
88
1897/10000
89 19349/100000
90
2467/12500
91 20131/100000
92 10267/50000
93
1309/6250
94 21363/100000
95 21791/100000
96 11113/50000
97 22671/100000
98
5781/25000
99 23587/100000
100 24059/100000
101
1227/5000
102 25031/100000
103 25531/100000
104 13021/50000
105 26563/100000
106 13547/50000
107
6909/25000
108
7047/25000
109
1797/6250
110 29327/100000
111 14957/50000
112
1907/6250
113 15561/50000
114
6349/20000
115
1619/5000
116 33027/100000
117
4211/12500
118 17181/50000
119 35049/100000
120 17717/50000
121
2239/6250
122 18109/50000
123 36617/100000
124 37019/100000
125 37427/100000

106 ck

k

xk pk

4 423316 198 83179/100000
4 421474 199 42047/50000
4 419590 200 85019/100000
4 417671 201 42977/50000
869/1000
4 415705 202
4 413699 203
5491/6250
4 411641 204 44411/50000
4 409530 205 89799/100000
4 407357 206 90787/100000
4 405130 207 45893/50000
4 402846 208 18559/20000
4 400499 209 11727/12500
4 398094 210
2964/3125
4 395617 211 95891/100000
4 393080 212 48473/50000
4 390468 213 24503/25000
4 387788 214 99091/100000
4 385038 215
1
4 382210 216
1011/1000
4 379292 217 10221/10000
4 376284 218
5167/5000
4 373215 219 10447/10000
4 370070 220
5281/5000
4 366849 221
5339/5000
4 363567 222
2699/2500
4 360200 223
2183/2000
2207/2000
4 358019 224
4 355230 225
2789/2500
4 351681 226 11279/10000
4 348067 227 11403/10000
1441/1250
4 344388 228
4 340649 229
2331/2000
4 336868 230 11783/10000
4 333081 231 11913/10000
4 329287 232
3011/2500
4 325490 233
761/625
4 321700 234
1231/1000
4 317905 235
6223/5000
4 314117 236 12583/10000
4 310342 237 12721/10000
4 306582 238 12861/10000
4 302809 239 13003/10000
4 299022 240
6573/5000
4 295241 241
1329/1000
4 291468 242
3359/2500
4 287687 243
849/625
6867/5000
4 283659 244
4 278830 245
2777/2000
4 276526 246 14037/10000
4 274139 247
887/625
4 271691 248
3587/2500
4 269170 249
7253/5000
4 266765 250
2933/2000
4 264536 251 14827/10000

20

4
4
4
4
4
4
4
4
4
4
4
4
4
4
4
4
4
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2
2

106 ck
81261
79603
77969
76363
74785
73239
71734
70273
68866
67482
66124
64788
63476
62187
60922
59679
58443
57480
57541
57599
57652
57703
57750
57794
57833
57868
57898
57924
57946
57963
57977
57987
57992
57994
57992
57988
57979
57967
57953
57938
57922
57907
57890
57873
57856
57837
57818
57797
57776
57754
57736
57722
57711
57707

k

xk pk 106 ck

324
2299/625
325 37703/10000
326
19323/5000
327
9903/2500
328 40603/10000
329
20809/5000
330
21329/5000
331
10931/2500
332
22409/5000
333
22969/5000
334
23543/5000
335
6033/1250
336
4947/1000
337 50707/10000
338
2079/400
339
26637/5000
340
27303/5000
341 55971/10000
342
5737/1000
343
11761/2000
344
2411/400
345
30891/5000
346
31663/5000
347 64909/10000
348
16633/2500
349
13639/2000
350
699/100
351
4478/625
352
7523/1000
353
4937/625
354 82941/10000
355
5443/625
356 91443/10000
357
19203/2000
358
20163/2000
359
6616/625
360 111149/10000
361
58353/5000
362
61271/5000
363 128669/10000
364
67551/5000
365 141857/10000
366
2979/200
367
78199/5000
368
16
369
128/7
370
64/3
371
128/5
372
32
373
128/3
374
64
375
128

2 58517
2 58521
2 58521
2 58518
2 58516
2 58517
2 58516
2 58513
2 58507
2 58537
2 58534
2 58536
2 58535
2 58532
2 58532
2 58539
2 58546
2 58550
2 58552
2 58552
2 58551
2 58557
2 58565
2 58572
2 58576
2 58579
2 58579
2 58583
2 58575
2 58578
2 58581
2 58577
2 58608
2 58615
2 58628
2 58639
2 58646
2 58649
2 58648
2 58651
2 58661
2 58670
2 58678
2 58680
2 58694
2 58685
2 58675
2 58680
2 58696
2 58727
2 58771
2 58802
