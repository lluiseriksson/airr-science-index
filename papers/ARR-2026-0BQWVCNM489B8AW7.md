# Unconditional Resolution of Chasman's Free Plate Isoperimetric Conjecture with Nonzero Poisson's Ratio

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0BQWVCNM489B8AW7/](https://airr.science/papers/ARR-2026-0BQWVCNM489B8AW7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0BQWVCNM489B8AW7/ARR-2026-0BQWVCNM489B8AW7-v1.pdf](https://airr.science/papers/ARR-2026-0BQWVCNM489B8AW7/ARR-2026-0BQWVCNM489B8AW7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0BQWVCNM489B8AW7` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical analysis, Pure mathematics, Formalized mathematics
- **Keywords:** free plate, Szego-Weinberger inequality, Chasman conjecture, Poisson ratio, auxetic plate, spectral shape optimization, Bessel functions, biharmonic operator, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.20/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260bqwvcnm489b8aw7.v1](https://n2t.net/ark:/77985/a1arr20260bqwvcnm489b8aw7.v1)

## How to Cite

> Lluis Eriksson (2026). Unconditional Resolution of Chasman's Free Plate Isoperimetric Conjecture with Nonzero Poisson's Ratio. AIRR.SCIENCE, ARR-2026-0BQWVCNM489B8AW7 (v1). https://airr.science/papers/ARR-2026-0BQWVCNM489B8AW7/

```bibtex
@article{arr_2026_0bqwvcnm489b8aw7,
  author  = {Lluis Eriksson},
  title   = {{Unconditional Resolution of Chasman's Free Plate Isoperimetric Conjecture with Nonzero Poisson's Ratio}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0BQWVCNM489B8AW7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0BQWVCNM489B8AW7/},
}
```

## Abstract

We prove unconditionally the Szego-Weinberger type isoperimetric inequality for the fundamental tone of a vibrating free plate under lateral tension with arbitrary physically admissible Poisson's ratio: for every dimension d >= 2, every positive tension tau > 0, every Poisson's ratio sigma in (-1/(d-1), 1), and every bounded smooth domain Omega subset R^d with equimeasurable ball Omega*, omega_1(Omega; tau, sigma) <= omega_1(Omega*; tau, sigma), with equality if and only if Omega is a ball. This settles the full parameter range left open in L. M. Chasman (Applicable Analysis 95(8):1700 to 1735, 2016; arXiv:1412.4152), removes its unproved simple-angular-dependence hypothesis on the ball's fundamental mode, and repairs a structural obstruction in its nonzero-sigma trial-function proof. Specifically, we first remove the ball fundamental mode hypothesis across all (d, tau, sigma) by direct Neumann comparison and establish 0 < a_1*(tau, sigma) <= a_1*(tau, 1) < p_{1,1} < sqrt(d+2) via an exact perfect-square slope identity at sigma = 1. Second, via an exact completion of the square for the Weinberger energy density N[rho] = (M rho)^2 + H_sigma[rho], we show that the C^1 linear exterior extension suffers a strictly positive upward jump discontinuity N[rho_lin](1+) - N[rho_lin](1-) = sigma^2 (d-1)^2 (R(1) - R'(1))^2 > 0 at r = 1 for every nonzero sigma, violating partial monotonicity across the entire nonzero parameter range. We resolve this obstruction completely and without external polynomial certificates: interior monotonicity H_sigma'[R](r) < 0 on (0, 1) is proved in closed form from an elementary tension-to-curvature bound (d+2)y(r) < (3/2) tau R(r) reducing to 3t^2 - 5t + 4 > 0, and jump-free C^2([0, infinity)) exterior extensions are constructed in two exhaustive regimes: an exact M-harmonic extension whenever c_1 >= 0 (covering all sigma in [0, 1) and mild auxetic states), and a C^2 power-law extension rho'(r) = R'(1) r^(-kappa) in the strongly auxetic regime c_1 < 0, controlled by a Riccati subsolution and sixth-power domination. Every proof step is displayed in full in the manuscript, and all 27 algebraic identities and polynomial positivity bounds are independently formalized in standalone Init-only Lean 4.36.0 (axioms strictly within {propext, Quot.sound}) and checked in exact rational Python and 50-digit mpmath suites.

## Full Text

AIRR.SCIENCE · ARR-2026-0BQWVCNM489B8AW7 Mathematics [v1] 13 Dec 2026

Unconditional Resolution of Chasman’s Free Plate
Isoperimetric Conjecture with Nonzero Poisson’s Ratio
Lluı́s Eriksson
December 2026

Abstract
We prove unconditionally the Szegő-Weinberger type isoperimetric inequality for the
fundamental tone of a vibrating free plate under lateral tension with arbitrary physically
admissible Poisson’s ratio: for every dimension d ≥ 2, every positive tension τ > 0, every
1
Poisson’s ratio σ ∈ (− d−1
, 1), and every bounded smooth domain Ω ⊂ Rd with equimeasur∗
able ball Ω , ω1 (Ω; τ, σ) ≤ ω1 (Ω∗ ; τ, σ), with equality if and only if Ω is a ball. This settles
the full parameter range left open in L. M. Chasman (Applicable Analysis 95(8):1700 to 1735,
2016; arXiv:1412.4152), removes its unproved simple-angular-dependence hypothesis on the
ball’s fundamental mode, and repairs a structural obstruction in its nonzero-σ trial-function
proof.
Specifically, we first remove the ball fundamental mode hypothesis across all (d, τ, σ) by
direct Neumann comparison
and establish the sharp radial wavenumber bound 0 < a∗1 (τ, σ) ≤
√
∗
a1 (τ, 1) < p1,1 < d + 2 via an exact perfect-square slope identity at σ = 1. Second, via an
exact completion of the square for the Weinberger energy density N [ρ] = (M ρ)2 + Hσ [ρ],
we show that the C 1 linear exterior extension used at σ = 0 and in Chasman’s 2016
analysis suffers a strictly positive upward jump discontinuity N [ρlin ](1+ ) − N [ρlin ](1− ) =
σ 2 (d − 1)2 (R(1) − R′ (1))2 > 0 at r = 1 for every nonzero σ ̸= 0, violating partial monotonicity
across the entire nonzero parameter range. We resolve this obstruction completely and without
external polynomial certificates: interior monotonicity Hσ′ [R](r) < 0 on (0, 1) is proved in
closed form from an elementary tension-to-curvature bound (d + 2)y(r) < 23 τ R(r) reducing to
the quadratic 3t2 − 5t + 4 > 0, and jump-free C 2 ([0, ∞)) exterior extensions are constructed
in two exhaustive regimes: an exact M -harmonic extension whenever c1 ≥ 0 (covering all
σ ∈ [0, 1) and mild auxetic states), and a C 2 power-law extension ρ̃′ (r) = R′ (1)r−κ in
the strongly auxetic regime c1 < 0, controlled by a Riccati subsolution and sixth-power
domination. Every proof step is displayed in full in this manuscript; all algebraic identities and
polynomial positivity bounds are additionally checked in a standalone Init-only Lean 4.36.0
development and an exact rational Python suite.

1

Introduction and Main Results

1.1

Background, Prior Work, and Obstructions

The classical Szegő-Weinberger inequality asserts that among all bounded Lipschitz domains
Ω ⊂ Rd of fixed volume, the ball uniquely maximizes the first nonzero Neumann eigenvalue µ1 (Ω)
of the Laplacian. Proved for d = 2 by Szegő [6] via conformal mapping (answering a conjecture
of Kornhauser and Stakgold [4]) and extended to all dimensions d ≥ 2 by Weinberger [8] via
radial trial functions and mass rearrangement, it serves as the benchmark free-boundary spectral
isoperimetric theorem.
The fourth-order elastic counterpart is the vibrating free plate under lateral tension τ > 0
1
with Poisson’s ratio σ ∈ (− d−1
, 1). For a bounded smooth domain Ω ⊂ Rd (d ≥ 2), the free

1


plate Rayleigh quotient on H 2 (Ω) \ {0} is
Z 

(1 − σ)|D2 u|2 + σ(∆u)2 + τ |∇u|2 dx
Z
,
Qτ,σ [u] = Ω
u2 dx

(1)

Ω

where |D2 u|2 =

Pd

i,j=1 (∂ij

u)2 denotes the squared Frobenius norm of the Hessian. By the exact

pointwise identity


d (1 − σ)|D2 u|2 + σ(∆u)2 = (1 − σ) d|D2 u|2 − (∆u)2 + 1 + σ(d − 1) (∆u)2

(2)

(Lean theorem coercivity decomp) and the Cauchy-Schwarz inequality d|D2 u|2 ≥ (∆u)2 , the
1
bending density is nonnegative and strictly positive whenever D2 u =
̸ 0, provided σ ∈ (− d−1
, 1).
Together with the tension term τ |∇u|2 (τ > 0), the quadratic form is coercive on the L2 (Ω)orthogonal complement of constants, yielding a discrete spectrum 0 = ω0 (Ω; τ, σ) < ω1 (Ω; τ, σ) ≤
ω2 (Ω; τ, σ) ≤ · · · → ∞ with fundamental tone


Z
ω1 (Ω; τ, σ) = inf Qτ,σ [u] : u ∈ H 2 (Ω) \ {0},
u dx = 0 .
(3)
Ω

On smoothly bounded domains, weak eigenfunctions are real-valued and smooth up to ∂Ω [3,
Proposition 4.2], satisfying ∆2 u − τ ∆u = ωu in Ω together with the natural free-plate boundary
conditions M u = 0 and V u = 0 on ∂Ω, where M and V denote the bending moment and
effective Kelvin-Kirchhoff shear operators [3, Section 7].
At zero Poisson’s ratio (σ = 0), Chasman [2] established ω1 (Ω; τ, 0) ≤ ω1 (Ω∗ ; τ, 0) for all
d ≥ 2 and τ > 0 by extending the ball’s ℓ = 1 radial eigenfunction linearly outside Bd . In a
1
subsequent paper, Chasman [3] (arXiv:1412.4152) studied nonzero Poisson’s ratio σ ∈ (− d−1
, 1)
and stated her main result [3, Theorem 3.1] subject to two kinds of limitations:
1. Unproved ball fundamental mode hypothesis: Theorem 3.1 of [3] explicitly assumes
that the fundamental mode of the ball Ω∗ has simple angular dependence (ℓ = 1). In [3,
Proposition 8.2], Chasman ruled out only the radial sector ℓ = 0 for σ ∈ [0, 1), leaving
1
both higher angular modes (ℓ ≥ 2) and the entire auxetic range σ ∈ (− d−1
, 0) unproved
and conjectural.
2. Excluded parameter regimes: Even under the ℓ = 1 hypothesis, [3, Theorem 3.1]
required one of three restrictions: (i) d = 2 with σ > −51/97 or τ ≥ 3(1 − σ)/(1 + σ); (ii)
d = 3; or (iii) d ≥ 4 with σ ≤ 0 or τ ≥ (d + 2)/2. Thus both the low-tension positive-σ
regime in dimensions d ≥ 4 (σ > 0, 0 < τ < (d + 2)/2) and the strongly auxetic planar
regime (d = 2, −1 < σ ≤ −51/97, 0 < τ < 3(1 − σ)/(1 + σ)) were left open.
3. Universal jump-discontinuity obstruction in the linear extension proof: In [3,
Section 9 and Section 10], Chasman again defined the radial trial function by linear exterior
extension ρlin (r) = R(1) + (r − 1)R′ (1) (r ≥ 1) and split the Weinberger energy density as
N [ρ] = (1−σ)(ρ′′ )2 +(1−σ)h(r)+σg(r) (for σ > 0), where g(r) = (∆r ρ)2 +τ ((ρ′ )2 + d−1
ρ2 )
r2
′′
and ∆r ρ = ρ − (d − 1)y(r) (with the corresponding auxetic decomposition N [ρ] =
(1 + α)(ρ′′ )2 + Ñ (r) for σ = −α < 0). Because R′′ (1− ) = σ(d − 1)y(1) ̸= 0 = ρ′′lin (1+ )
whenever σ ̸= 0, the radial Laplacian ∆r ρ jumps across r = 1 from (σ − 1)(d − 1)y(1)
to −(d − 1)y(1). For σ > 0, g(r) therefore suffers a strictly positive upward jump
σ(2 − σ)(d − 1)2 y(1)2 > 0 across r = 1 (overlooked in [3, Section 10], which checked
g ′ (r) < 0 on (0, 1) and (1, ∞) separately); for σ = −α < 0, the term −α(∆r ρ)2 in Ñ (r)
jumps upward by α((1 + α)2 − 1)(d − 1)2 y(1)2 > 0. In both signs of σ ̸= 0, the upward
jump in σ(∆r ρ)2 strictly exceeds the downward drop (1 − σ)σ 2 (d − 1)2 y(1)2 of (1 − σ)(ρ′′ )2 ,
producing the net upward jump (10) below. Thus partial monotonicity of N [ρlin ] fails at
r = 1 for every nonzero σ.
2


1.2

Main Theorems

In this paper we resolve all three issues unconditionally across the entire admissible parameter
1
space (d, τ, σ) ∈ N≥2 × (0, ∞) × (− d−1
, 1), using a completely self-contained proof in which every
algebraic inequality is displayed explicitly in the text.
1
Theorem 1.1 (Main Isoperimetric Theorem). Let d ≥ 2, τ > 0, and σ ∈ (− d−1
, 1). For every
∗
d
bounded smooth domain Ω ⊂ R , let Ω denote a ball having the same d-dimensional Lebesgue
measure as Ω. Then
ω1 (Ω; τ, σ) ≤ ω1 (Ω∗ ; τ, σ),
(4)

with equality if and only if Ω is a ball.
Theorem 1.2 (Ball Fundamental Mode Structure and Wavenumber Enclosure). Let d ≥ 2,
1
τ > 0, and σ ∈ (− d−1
, 1). On the unit ball Bd ⊂ Rd , the first nonzero free plate eigenvalue
ω1 (Bd ; τ, σ) is attained strictly and exclusively in the angular momentum sector ℓ = 1 (with
multiplicity d). Its eigenfunctions√ take the form uk (x) = R(r)xk /r (k = 1, . . . , d), where
R(r) = j1 (ar) + γi1 (br) with b = a2 + τ , γ > 0, and ω1 (Bd ; τ, σ) = a2 b2 . Furthermore, the
radial wavenumber a = a∗1 (τ, σ) satisfies
√
0 < a∗1 (τ, σ) ≤ a∗1 (τ, 1) < p1,1 < d + 2,
τ (d + 1) < τ p21,1 < ω1 (Bd ; τ, σ) < τ (d + 2), (5)
where p1,1 is the first positive zero of j1′ .
For any radial profile ρ ∈ C 2 ((0, ∞)), define the curvature deficit and radial bending moment
y(r) :=

ρ(r) − rρ′ (r)
,
r2

M ρ(r) := ρ′′ (r) − σ(d − 1)y(r),

(6)

and the Weinberger summed energy density


 
2
d−1
′′
2
2
2
′′
′
2
N [ρ](r) := (1−σ) (ρ (r)) +3(d−1)y(r) +σ ρ (r)−(d−1)y(r) +τ (ρ (r)) + 2 ρ(r) .
r
(7)
Theorem 1.3 (Exact Completion of the Square and Universal Jump Obstruction). For every
1
d ≥ 2, τ > 0, σ ∈ (− d−1
, 1), and every C 2 radial function ρ on (0, ∞), the Weinberger energy
density admits the exact completion of the square
2
N [ρ](r) = M ρ(r) + Hσ [ρ](r),
(8)
where the reduced energy density is


d−1
2
′
2
2
Hσ [ρ](r) := Cσ (d−1)y(r) +τ (ρ (r)) + 2 ρ(r) ,
r


Cσ := (1−σ) 3+σ(d−1) > 0. (9)

In particular, if R is the ℓ = 1 fundamental radial eigenfunction on Bd and ρlin (r) := R(1) +
(r − 1)R′ (1) (r ≥ 1) is the C 1 linear exterior extension, then M R(1− ) = 0 whereas ρ′′lin (1+ ) = 0,
producing the strictly positive upward jump
2
N [ρlin ](1+ ) − N [ρlin ](1− ) = σ 2 (d − 1)2 R(1) − R′ (1) > 0
(10)
1
for every d ≥ 2, every τ > 0, and every nonzero σ ∈ (− d−1
, 1) \ {0}.

Theorem 1.3 shows that matching ρ̃′′ (1+ ) = R′′ (1− ) = σ(d − 1)y(1) is both necessary and
sufficient to eliminate the jump at r = 1, while simultaneously placing ρ̃ in C 2 ([0, ∞)) and hence
the vector trial functions uk (x) = ρ̃(|x|)xk /|x| in C 2 (Rd ) ⊂ H 2 (Ω).
3


Theorem 1.4 (Universal Interior Monotonicity and Jump-Free C 2 Exterior Extensions). Let
1
d ≥ 2, τ > 0, σ ∈ (− d−1
, 1), and let R(r) = j1 (ar) + γi1 (br) be the ℓ = 1 fundamental radial
d
eigenfunction on B .
1. (Interior monotonicity.) For all r ∈ (0, 1), Hσ′ [R](r) < 0. Consequently,
N [R](r) ≥ Hσ [R](r) > Hσ [R](1) = N [R](1)

for all r ∈ [0, 1),

(11)

with strict inequality N [R](r) > Hσ [R](r) for all r ∈ (0, 1) (and M R(0) = 0 at r = 0).
2. (Jump-free C 2 exterior extension.) Define
c1 :=

R′ (1) + σ(d − 1)R(1)
,
1 + σ(d − 1)

c2 :=

R(1) − R′ (1)
> 0.
1 + σ(d − 1)

(12)

 Regime I (c1 ≥ 0, covering all σ ∈ [0, 1) and mild auxetic states): The M -harmonic
extension
ρ̃(r) := c1 r + c2 r−σ(d−1)
(r ≥ 1)
(13)

satisfies ρ̃ ∈ C 2 ([0, ∞)), M ρ̃(r) ≡ 0, ρ̃′ (r) > 0, and N [ρ̃]′ (r) < 0 for all r > 1.
1
, 0) with β := α(d − 1) ∈ (0, 1)):
 Regime II (c1 < 0, necessarily σ = −α ∈ (− d−1
′
′
Setting κ := β(R(1) − R (1))/R (1) > 1 − β > 0, the power-law extension defined on
[1, ∞) by
ρ̃′ (r) := R′ (1)r−κ ,
ρ̃(1) := R(1)
(14)

satisfies ρ̃ ∈ C 2 ([0, ∞)), ρ̃′ (r) > 0, and N [ρ̃]′ (r) < 0 for all r > 1.
In both regimes, ρ̃ is strictly positive and strictly increasing on (0, ∞), and N [ρ̃] is strictly
partially monotone about r = 1: N [ρ̃](r) > N [ρ̃](1) for r ∈ [0, 1) and N [ρ̃](r) < N [ρ̃](1) for
r ∈ (1, ∞).

1.3

Organization of the Paper

Section 2 records the radial free-plate boundary conditions on Bd and proves Theorem 1.3.
Section 3 proves our elementary Bessel bounds (Rayleigh first sum, two-level refinement giving
(ν)
p21,1 > d + 1 and j3 /j1 ≤ 3/10, Riccati subsolution for xi , and a priori eigenvalue enclosure).
Section 4 proves Theorem 1.2. Section 5 proves the elementary tension-to-curvature bound
(d + 2)y(r) < 32 τ R(r) and interior monotonicity (Theorem 1.4(1)). Section 6 proves jump-free
C 2 exterior monotonicity in Regimes I and II (Theorem 1.4(2)). Section 7 executes the scaling
reduction, Brouwer center-of-mass translation, Weinberger rearrangement, and rigidity argument
to prove Theorem 1.1. Section 8 summarizes the accompanying machine-checked algebraic
formalization and numerical cross-checks.

2

Preliminaries on the Unit Ball and the Jump Obstruction

2.1

Ultraspherical Bessel Functions and Secular Determinants

For ℓ ∈ N0 and d ≥ 2, set ν := ℓ + d2 − 1 ≥ 0, and define the ultraspherical Bessel and modified
Bessel functions
jℓ (z) := z 1−d/2 Jν (z),
iℓ (z) := z 1−d/2 Iν (z),
(15)
along with the positive ratios and logarithmic derivatives
(ν)

xj (a) :=

aJν+1 (a)
,
Jν (a)

(ν)

xi (b) :=

bIν+1 (b)
,
Iν (b)

(ν)

qj := ℓ − xj (a),

4

(ν)

qi := ℓ + xi (b). (16)


By the standard Bessel recurrences zJν′ (z) = νJν (z)−zJν+1 (z) and zIν′ (z) = νIν (z)+zIν+1 (z) [7,
5],
bi′ℓ (b)
ajℓ′ (a)
(ν)
(ν)
= ℓ − xj (a) = qj ,
= ℓ + xi (b) = qi .
(17)
jℓ (a)
iℓ (b)
Setting Kℓ := ℓ(ℓ + d − 2), the functions jℓ and iℓ satisfy the radial ODEs


d−1 ′
d−1 ′
Kℓ
Kℓ
′′
′′
jℓ (z) +
iℓ (z) +
j (z) + 1 − 2 jℓ (z) = 0,
i (z) − 1 + 2 iℓ (z) = 0. (18)
z ℓ
z
z ℓ
z
For any positive eigenvalue ω > 0 and τ > 0, the characteristic polynomial λ2 − τ λ − ω = 0
has one strictly negative root −a2 < 0 and one strictly positive
root b2 = a2 + τ > τ , factoring
√
2
2
2
∆ − τ ∆ − ω = (∆ + a )(∆ − b ) with real a > 0 and b = a2 + τ > 0. Expanding in spherical
harmonics u(x) = Rℓ (r)Yℓ (θ) and retaining the solutions regular at r = 0, every nonzero
eigenfunction on Bd has radial part
p
Rℓ (r) = jℓ (ar) + γℓ iℓ (br),
b = a2 + τ ,
ω = a2 b2 = a2 (a2 + τ ).
(19)
d
With s := 1 − σ ∈ (0, d−1
), the natural free-plate boundary conditions Mℓ Rℓ (1) = 0 and
d
Vℓ Rℓ (1) = 0 on ∂B (see [3, Proposition 7.2]) read


Mℓ Rℓ (1) := Rℓ′′ (1) + σ (d − 1)Rℓ′ (1) − Kℓ Rℓ (1) = 0,
(20)

Vℓ Rℓ (1) := Rℓ′′′ (1) + (d − 1)Rℓ′′ (1) − d − 1 + (2 − σ)Kℓ + τ Rℓ′ (1) + (3 − σ)Kℓ Rℓ (1) = 0.
(21)

Evaluating on jℓ (ar) and iℓ (br) and using (18) to eliminate second and third derivatives at r = 1
gives
Mℓ [jℓ (a·)](1)
Mℓ [iℓ (b·)](1)
= sKℓ − a2 − s(d − 1)qj , Mi :=
= sKℓ + b2 − s(d − 1)qi ,
jℓ (a)
iℓ (b)
(22)
−Vℓ [jℓ (a·)](1)
−Vℓ [iℓ (b·)](1)
Vj :=
= (b2 + sKℓ )qj − sKℓ ,
Vi :=
= (−a2 + sKℓ )qi − sKℓ .
jℓ (a)
iℓ (b)
(23)

Mj :=

Hence a > 0 yields an eigenfunction in sector ℓ if and only if the secular determinant

Wℓ (a; σ) := jℓ (a)iℓ (b) Mj Vi − Mi Vj

(24)

j (a)M

vanishes, with coupling constant γℓ = − iℓℓ (b)Mij whenever Mi ̸= 0.
For ℓ = 1, K1 = d − 1, so (20) reduces to M R(1) = R′′ (1) − σ(d − 1)(R(1) − R′ (1)) = 0,
matching (6). Likewise, Vj j1 (a) + γVi i1 (b) = 0 simplifies via R(1) = j1 (a) + γi1 (b) and
R′ (1) = qj j1 (a) + γqi i1 (b) to the shear identity

b2 j1 (a)qj − γa2 i1 (b)qi = (1 − σ)(d − 1) R(1) − R′ (1) .
(25)

2.2

Proof of Theorem 1.3

Proof of Theorem 1.3. Writing p := ρ′′ (r) and y := y(r) in (7) and expanding the bending
quadratic form yields

2
(1 − σ) p2 + 3(d − 1)y 2 + σ p − (d − 1)y

= p2 − 2σ(d − 1)py + (d − 1) 3(1 − σ) + σ(d − 1) y 2
2

= p − σ(d − 1)y + (1 − σ) 3 + σ(d − 1) (d − 1)y 2
2
= M ρ(r) + Cσ (d − 1)y 2
5


1
(Lean theorem completion of square). Since σ ∈ (− d−1
, 1), both 1 − σ > 0 and 3 + σ(d − 1) >
d−1 2
′
2
2 > 0, so Cσ > 0. Adding τ ((ρ ) + r2 ρ ) yields (8) and (9).
For the C 1 linear exterior extension ρlin (r) = R(1) + (r − 1)R′ (1) (r ≥ 1), the functions ρlin ,
ρ′lin , y, and hence Hσ [ρlin ] are continuous at r = 1. On the interior side, M R(1− ) = 0 by (20),
so N [ρlin ](1− ) = Hσ [R](1). On the exterior side, ρ′′lin (1+ ) = 0, so M ρlin (1+ ) = −σ(d − 1)y(1) =
−σ(d − 1)(R(1) − R′ (1)). Therefore
2
2
2
N [ρlin ](1+ ) − N [ρlin ](1− ) = M ρlin (1+ ) − M R(1− ) = σ 2 (d − 1)2 R(1) − R′ (1)

(Lean theorem chasman jump identity). Because R(1) − R′ (1) = y(1) > 0 for every (d, τ, σ)
(proved independently in Lemma 5.1), the jump (10) is strictly positive whenever σ ̸= 0 (Lean
theorem chasman jump pos).

3

Self-Contained Elementary Bessel Toolkit

Throughout, jµ,1 > 0 denotes the first positive zero of Jµ . All estimates in this section are
proved directly from Mittag-Leffler partial-fraction expansions, the three-term Bessel recurrence,
and Riccati ODE comparisons.
(µ)

Lemma 3.1 (Rayleigh First Sum and Rational Bounds on xj

(µ)

and xi ). For every real µ ≥ 0:

2 > 4(µ + 1).
1. jµ,1
(µ)

2

a
2. For all a ∈ (0, jµ,1 ), xj (a) > 2(µ+1)
. Whenever a2 < 2(µ + 2) (in particular, for all
µ ≥ d/2 and a2 < d + 2),
a2
(µ)
xj (a) <
,
(26)
a2
2(µ + 1) − µ+2

with strictly positive denominator.
3. For all b > 0,
b2

(µ)

b2

2(µ + 1) + 2(µ+2)

< xi (b) <

b2
.
2(µ + 1)

(27)

Proof. By the Hadamard product for Jµ [7, Section 15.41],
(µ)

xj (a) =

∞
X
k=1

2a2
2
jµ,k − a2

(0 < a < jµ,1 ),

(µ)

xi (b) =

∞
X

2b2

j 2 + b2
k=1 µ,k

(b > 0),

(28)

P∞ −2
−2
1
1
with Rayleigh’s first sum
k=1 jµ,k = 4(µ+1) . Retaining only k = 1 gives jµ,1 < 4(µ+1) ,
proving (1).
P∞ −2
(µ)
a2
2 −a2 < j 2 for a ∈ (0, j
2
For (2), since 0 < jµ,k
µ,1 ), (28) gives xj (a) > 2a
k=1 jµ,k = 2(µ+1) .
µ,k
2
Whenever a2 < 2(µ + 2), part (1) gives jµ+1,1
> 4(µ + 2) > 2a2 , so every denominator
2

2
2
at order µ + 1 satisfies jµ+1,k
− a2 ≥ jµ+1,k
(1 − j 2a

µ+1,1

(µ+1)

2

2
) > 12 jµ+1,k
. Summing (28) yields

2

2

a
a
a
xj
(a) < 2 · 2(µ+2)
= µ+2
< 2 ≤ 2(µ + 1), so 2(µ + 1) − µ+2
> 0 strictly for every µ ≥ 0.
Substituting into the Bessel three-term recurrence
(µ)

xj (a) =

a2
(µ+1)

2(µ + 1) − xj

(µ)

,

xi (b) =

(a)

b2
(µ+1)

2(µ + 1) + xi

(29)
(b)

establishes (26).
b2
2 + b2 > j 2 in (28) gives x(µ) (b) <
For (3), jµ,k
i
µ,k
2(µ+1) for all µ ≥ 0 and b > 0. Substituting
this upper bound at order µ + 1 into the second identity of (29) gives the lower bound in (27).
6


Lemma 3.2 (Two-Level Rayleigh Refinement: p21,1 > d + 1 and j3 /j1 ≤ 3/10). For every integer
d ≥ 2 (setting D := d − 2 ≥ 0):
√
1. For all a ∈ (0, d + 2],
(d/2)

xj

(a) <

a2
,
D2L (a2 )

D2L (A) := (d + 2) −

A
> 0.
2A
(d + 4) − d+6

(30)

(d/2) √
In particular, D2L (d + 1) > d + 1, so xj
( d + 1) < 1 and therefore the first positive
′
zero p1,1 of j1 satisfies
d + 1 < p21,1 < d + 2.
(31)

2. For all z ∈ (0,

√

d + 2],
j3 (z)
(d + 4)(d + 6)
3
<
≤ .
2
j1 (z)
(d + 2)(d + 8d + 20)
10

(32)

2
> 4(d/2 + 3) = 2(d + 6) > 2A, so as in
Proof. For A := a2 ≤ d + 2, Lemma 3.1(1) gives jd/2+2,1
(d/2+2)

Lemma 3.1(2), xj
(d/2+1)

xj

(a) <

2A
(a) < d+6
. Applying (29) twice yields

A
,
2A
(d + 4) − d+6

(d/2)

xj

(a) <

A
A
=
,
A
D
(d + 2) − (d+4)− 2A
2L (A)
d+6

provided the inner and outer denominators are positive. Since both denominators are decreasing
in A, it suffices to check A = d + 2: here (d + 4)(d + 6) − 2(d + 2) = d2 + 8d + 20 > 0
and (d + 2)(d2 + 8d + 20) − (d + 2)(d + 6) = (d + 2)(d2 + 7d + 14) > 0. Evaluating at
A = d + 1 (d = D + 2) gives denin := (d + 4)(d + 6) − 2(d + 1) = D2 + 12D + 42 > 0,
denout := (d + 2)denin − (d + 1)(d + 6) = D3 + 15D2 + 79D + 144 > 0, and
denout − (d + 1) denin = D + 18 > 0

(33)
(d/2) √

(Lean theorem two level rayleigh p11 pos). Hence D2L (d + 1) > d + 1, so xj

( d + 1) < 1.

(d/2)
(d/2)
Because aj1′ (a)/j1 (a) = 1 − xj
(a) and xj
is strictly increasing on (0, jd/2,1 ) by (28), we
(d/2) √
2
conclude p1,1 > d + 1. Conversely, Lemma 3.1(2) gives xj
( d + 2) > 1, so p21,1 < d + 2.

For (2), by (15) and (16),
(d/2)

xj
(z) (d/2+1)
Jd/2+2 (z)
j3 (z)
=
=
xj
(z).
2
j1 (z)
Jd/2 (z)
z
(d/2)

(z)
d+4
d+4
< (d+2)(d+4)−2z
2 ≤ (d+2)2 , while
z2
(d/2+1)
(d+2)(d+6)
z 2 (d+6)
Lemma 3.1(2) at µ = d/2 + 1 gives xj
(z) < (d+4)(d+6)−2z
2 ≤ d2 +8d+20 . Multiplying gives

For 0 < z 2 ≤ d + 2, Lemma 3.1(2) at µ = d/2 gives

xj

the first inequality in (32), and the identity
3(d + 2)(d2 + 8d + 20) − 10(d + 4)(d + 6) = 3D3 + 38D2 + 124D ≥ 0
(Lean theorem j3 over j1 three tenths nonneg) proves the second.
(ν)

Lemma 3.3 (Riccati Subsolution Lower Bound for xi ). For every real ν ≥ 0 and every b > 0,
(ν)

xi (b) >

p
b2 + (ν + 1)2 − (ν + 1).

7

(34)


(ν)

′
Proof. Differentiating x(b) := xi (b) = bIν+1 (b)/Iν (b) via bIν+1
= bIν − (ν + 1)Iν+1 and
′
bIν = νIν + bIν+1 gives the Riccati ODE

bx′ (b) = b2 − 2νx(b) − x(b)2
(b > 0).
√
b2
Let m := ν + 1 ≥ 1, S(b) := b2 + m2 > m, and g(b) := S(b) − m. Then bg ′ (b) = S(b)
, while
2
2
2
2
2
b = S − m = (S − m)(S + m) gives b − 2mg − g = (S − m)[(S + m) − 2m − (S − m)] = 0,
hence
2
S(b) − m
S(b)2 − m2
2
2
′
b − 2νg(b) − g(b) − bg (b) = 2(S(b) − m) −
=
>0
S(b)
S(b)
for all b > 0, using the identity 2(S − m)S − (S 2 − m2 ) = (S − m)2 (formalized in Lean as
b4
b2
− 8m2 (m+1)
riccati subsolution square). Near b = 0+ , (29) gives x(b) = 2m
+ O(b6 ) while
2

4

4

b
b
b
6
6
g(b) = 2m
− 8m
3 + O(b ), so x(b) − g(b) = 8m3 (m+1) + O(b ) > 0 for all sufficiently small b > 0.
At any hypothetical smallest positive zero b0 > 0 of x − g, we would have x(b0 ) = g(b0 ) and
(x − g)′ (b0 ) ≤ 0, contradicting b0 (x − g)′ (b0 ) = (S(b0 ) − m)2 /S(b0 ) > 0.
1
Lemma 3.4 (A Priori Eigenvalue Enclosure on Bd ). For every d ≥ 2, τ > 0, and σ ∈ (− d−1
, 1),

τ (d + 1) < τ p21,1 < ω1 (Bd ; τ, σ) < τ (d + 2).

(35)

Consequently, every eigenfunction attaining ω1 (Bd ; τ, σ) has real radial wavenumber a > 0
satisfying
a4
a2 (d + 2)
2
2
a2 < d + 2,
τ>
,
b
=
a
+
τ
>
.
(36)
d + 2 − a2
d + 2 − a2
function u(x) = x1 into (1). Since D2 x1 ≡ 0, ∆x1 ≡ 0,
Proof. Insert theRmean-zero coordinate
R
1
1
2
2
2
|∇x1 | ≡ 1, and Bd x1 dx = d Bd r dx = d+2
|Bd |, we obtain Qτ,σ [x1 ] = τ (d + 2). By elliptic
boundary regularity on the smooth domain Bd [3, Proposition 4.2 and Section 7], every minimizer
of (3) is smooth up to ∂Bd and satisfies the natural boundary conditions M u = V u = 0 on ∂Bd .
d
Because V (x1 ) = −τ x1 ̸= 0 on ∂Bd , x1 is not a minimizer,
R so ω1 (B ; τ, σ) < τ (d + 2).
2
d
For the lower bound, let u ∈ H (B ) \ {0} with Bd u dx = 0 be an eigenfunction for
ω1 (Bd ; τ, σ). Since no nonconstant affine function satisfies V u = 0 on ∂Bd , we have D2 u ̸≡ 0,
so (2) implies strictly positive bending energy. Dropping the bending term in (1) gives
R
2
d |∇u| dx
d
≥ τ µ1 (Bd ) = τ p21,1 > τ (d + 1),
ω1 (B ; τ, σ) = Qτ,σ [u] > τ BR
2 dx
u
d
B
using Lemma 3.2(1) and µ1 (Bd ) = p21,1 [8]. Finally, a2 (a2 + τ ) = ω1 < τ (d + 2) immediately
2

4

a (d+2)
a
2
2
yields a2 < d + 2, τ > d+2−a
2 , and b = a + τ > d+2−a2 .

4

Proof of Theorem 1.2: Ball Fundamental Mode Structure

1
Proof of Theorem 1.2. Fix d ≥ 2, τ > 0, and σ ∈ (− d−1
, 1). We first exclude every angular
sector ℓ ̸= 1 by direct Neumann comparison, and then establish the sharp wavenumber bound
a∗1 (τ, σ) ≤ a∗1 (τ, 1) < p1,1 .

Step 1: Exclusion of all sectors ℓ ̸= 1. Let u(x) = Rℓ (r)Yℓ (θ) be any nonzero mean-zero
free-plate eigenfunction on Bd in angular sector ℓ ̸= 1 with eigenvalue ω > 0. Since u is not
affine (D2 u ̸≡ 0), the coercivity identity (2) implies strictly positive bending energy, whence
R
2
d |∇u| dx
ω = Qτ,σ [u] > τ BR
≥ τ µ1,ℓ (Bd ),
2 dx
u
Bd
8


where µ1,ℓ (Bd ) denotes the first nonzero Neumann eigenvalue of −∆ on Bd restricted to spherical
harmonics of degree ℓ.
 For ℓ = 0, the first nonconstant radial Neumann eigenfunction is j0 (p0,1 r) where p0,1 > 0
is the first positive zero of j0′ (z) = −j1 (z), so p0,1 = jd/2,1 . By Lemma 3.1(1), µ1,0 (Bd ) =
2
jd/2,1
> 4(d/2 + 1) = 2d + 4 > d + 2.
 For ℓ ≥ 2, the first Neumann eigenfunction in sector ℓ is jℓ (pℓ,1 r)Yℓ (θ), where pℓ,1 > 0 is
the first positive zero of jℓ′ . Since jℓ (z) > 0 and jℓ′ (z) > 0 on (0, pℓ,1 ) with jℓ′ (pℓ,1 ) = 0, we
have jℓ′′ (pℓ,1 ) ≤ 0. Evaluating the radial ODE (18) at z = pℓ,1 yields
!
Kℓ
1− 2
jℓ (pℓ,1 ) = −jℓ′′ (pℓ,1 ) ≥ 0,
pℓ,1

so µ1,ℓ (Bd ) = p2ℓ,1 ≥ Kℓ = ℓ(ℓ + d − 2) ≥ 2d ≥ d + 2 for every ℓ ≥ 2 and d ≥ 2.
In both cases ω > τ µ1,ℓ (Bd ) ≥ τ (d + 2) > ω1 (Bd ; τ, σ) by Lemma 3.4. Therefore ω1 (Bd ; τ, σ) is
attained strictly and exclusively in sector ℓ = 1 (multiplicity d).
√
∗ (τ, 1) < p
Step 2: Sharp wavenumber bound 0√
< a∗1 (τ, σ) ≤
a
<
d + 2. In sector ℓ = 1
1,1
1
√
(K1 = d − 1, ν = d/2), note that jd/2,1 > 2d + 4 > d + 2 by Lemma 3.1(1), so j1 (a) > 0 and
√
i1 (b) > 0 on (0, d + 2].
√
(d/2)
(d/2)
As a → 0+ , xj
(a) = O(a2 ), b → τ , Mj = −a2 + s(d − 1)xj
(a) → 0, Vj → τ , and
(d/2) √
(d/2) √
τ
Mi → τ − s(d − 1)xi
( τ ). Since s(d − 1) = (1 − σ)(d − 1) < d and xi
( τ ) < d+2
(Lemma 3.1(3)),


W1 (a; σ)
2τ 2
(d/2) √
= −τ τ − s(d − 1)xi
< 0.
( τ) < −
d+2
a→0+ j1 (a)i1 (b)
lim

(37)

At the endpoint σ = 1 (s = 0), (22) and (23) give
W1 (a; 1)
= a4 qi − b4 qj = −b4 F1 (a),
j1 (a)i1 (b)

(d/2)

F1 (a) := 1 − xj

 a4

(d/2)
(a) − 4 1 + xi
(b) .
b

√
(d/2)
(d/2) √ 2
On (0, d + 2), xj
(a), a4 /b4 = (1 + τ /a2 )−2 , and xi
( a + τ ) are all strictly increasing
p4

in a, so F1 (a) is strictly decreasing, with F1 (0+ ) = 1 > 0 and F1 (p1,1 ) = − (p2 1,1
2 (1 +
1,1 +τ )
q
(d/2)
(d/2)
xi
( p21,1 + τ )) < 0 (since xj
(p1,1 ) = 1). Hence F1 has a unique zero a∗1 (τ, 1) ∈ (0, p1,1 ).
Now observe that at ℓ = 1, expanding Mj Vi − Mi Vj in s = 1 − σ gives s2 -coefficient
K1 (K1 − (d − 1))(qi − qj ) ≡ 0, so W1 (a; σ)/(j1 (a)i1 (b)) is affine in σ. Evaluating at a = a∗1 (τ, 1),
4
where a4 qi = b4 qj , and substituting qi = ab 4 qj yields the exact perfect-square identity

2
W1 a∗1 (τ, 1); σ
a2 + b2 2
= (1 − σ)(d − 1)
b qj − a2 ≥ 0
4
j1 (a)i1 (b)
a

(38)

(Lean theorem w1 perfect square nonneg, with A = a2 , B = b2 ). Combining (37) and (38) by
the intermediate value theorem, the smallest positive root a∗1 (τ, σ) of W1 (·; σ) satisfies
√
0 < a∗1 (τ, σ) ≤ a∗1 (τ, 1) < p1,1 < d + 2.
Because ω = a2 (a2 + τ ) is strictly increasing in a, this smallest root yields ω1 (Bd ; τ, σ). Strict
j (a)M
positivity of γ = − i11 (b)Mij is verified in Lemma 5.1(1) below. Combining with Lemma 3.4
proves (5).
9


5

Proof of Interior Monotonicity: Theorem 1.4(1)

1
Fix d ≥ 2, τ > 0, σ ∈ (− d−1
, 1), and let R(r) = j1 (ar) + γi1 (br) be the ℓ = 1 fundamental radial
√
d
eigenfunction on B , with a = a∗1 (τ, σ) ∈ (0, p1,1 ) and b = a2 + τ .

Lemma 5.1 (Sign Structure of R, y, and M R on (0, 1)). For every d ≥ 2, τ > 0, and
1
σ ∈ (− d−1
, 1):
j (a)M (a;σ̃)

2

4a
1. Defining γ(a, b; σ̃) := − i11 (b)Mji (b;σ̃) at fixed (a, b), we have −Mj (a; σ) > (d+2)
2 > 0,
2

2b
Mi (b; σ) > d+2
> 0, and


a2 j ′ (a)
1
= 2 ′2
> 0.
γ = γ(a, b; σ) > γ a, b; −
d−1
b i2 (b)

(39)

2. For all r ∈ (0, 1], R(r) > 0, R′ (r) > 0, y(r) > 0, and R′′ (r) + 3y(r) > 0.
3. For all r ∈ (0, 1), the radial bending moment satisfies M R(r) < 0.
d
Proof. For (1), recall s = 1 − σ < d−1
, so s(d − 1) < d. By Lemma 3.1(2) at µ = d/2 with
2

(d/2)

2

a (d+4)
a (d+4)
(a) < (d+2)(d+4)−2a
2 < (d+2)2 , whence


4a2
d(d + 4)
(d/2)
2
2
=
> 0.
−Mj (a; σ) = a − s(d − 1)xj
(a) > a 1 −
(d + 2)2
(d + 2)2

a2 < d + 2, xj

(d/2)

(d/2)

2

2

b
d
2b
By Lemma 3.1(3), xi
(b) < d+2
, so Mi (b; σ) = b2 − s(d − 1)xi
(b) > b2 (1 − d+2
) = d+2
>
0. Consequently γ > 0. Differentiating γ(a, b; σ̃) with respect to s̃ = 1 − σ̃ at fixed (a, b)
(d/2)

x

(d/2)

(d/2)

(b)

x

(d/2)

(a)

gives a numerator with the sign of a2 xi
(b) − b2 xj
(a) = a2 b2 ( i b2
− j a2 ) < 0
xj
xi
1
by Lemma 3.1(2),(3) (since b2 < d+2 < a2 ). Thus σ̃ 7→ γ(a, b; σ̃) is strictly increasing on
1
1
[− d−1
, 1], giving γ(a, b; σ) > γ(a, b; − d−1
). From the Bessel recurrences y[j1 (a·)](r) = ar j2 (ar),
y[i1 (b·)](r) = − rb i2 (br), j2′ (z) = j1 (z) − dz j2 (z), and i′2 (z) = i1 (z) − dz i2 (z), we have at any r > 0:
a
Mr [j1 (a·)] = −a2 j1 (ar) + s(d − 1) j2 (ar),
r

b
Mr [i1 (b·)] = b2 i1 (br) − s(d − 1) i2 (br). (40)
r

1
Evaluating at r = 1 with s̃(d − 1) = d (σ̃ = − d−1
) yields M1 [j1 (a·)] = −a2 j2′ (a) and M1 [i1 (b·)] =
2
′
b i2 (b), proving (39).
For (2), since 0 < ar ≤ a < p1,1 , we have j1 (ar) > 0 and j1′ (ar) > 0, while i1 (br) > 0,
′
i1 (br) > 0, and γ > 0; thus R(r) > 0 and R′ (r) > 0 on (0, 1]. Using d+2
z j2 (z) = j1 (z) + j3 (z)
d+2
and z i2 (z) = i1 (z) − i3 (z) with (18),


R′′ (r) + 3y(r) = − a2 j1 (ar) + (d + 2) ar j2 (ar) + γ b2 i1 (br) − (d + 2) rb i2 (br)

= a2 j3 (ar) + γb2 i3 (br) > 0
since 0 < ar <

√

for all r ∈ (0, 1],

(41)

d + 2 < jd/2+2,1 gives j3 (ar) > 0, and i3 (br) > 0.
2

d
a
a
For (3) and y(r) > 0, let λ := s(d−1)
d+2 ∈ (0, d+2 ). Substituting r j2 (ar) = d+2 (j1 (ar) + j3 (ar))
2

b
and rb i2 (br) = d+2
(i1 (br) − i3 (br)) into (40) gives
j3 (ar)
−Mr [j1 (a·)]
a2 j1 (ar) (1 − λ) − λ j1 (ar)
= 2
·
,
Mr [i1 (b·)]
b i1 (br) (1 − λ) + λ i3 (br)

(42)

i1 (br)

2

2

4a
2b
where both −Mr [j1 (a·)] > (d+2)
2 j1 (ar) > 0 and Mr [i1 (b·)] > d+2 i1 (br) > 0 for all r ∈ (0, 1] by
the estimate of (1) applied at argument ar ≤ a. Each factor on the right-hand side of (42) is
strictly decreasing in r ∈ (0, 1]:

10




(d/2)

xj
j1 (ar)
d
dr ln i1 (br) = −

 z 7→ j3 (z)/j1 (z) =

(d/2)

(ar)+xi
r

(d/2)

xj

(br)

(d/2+1)

(z) xj

z

z

< 0, so j1 (ar)/i1 (br) is strictly decreasing;
(z)

is strictly increasing on (0,

√

d + 2] by (28);

 z 7→ i3 (z)/i1 (z) = fd/2 (z) fd/2+1 (z), where fµ (z) := Iµ+1 (z)/Iµ (z), is strictly increasing on
2
(0, ∞). Indeed, fµ solves the Riccati ODE fµ′ (z) = 1 − 2µ+1
µ (z) − fµ (z) . Its positive
z f
p
−1
algebraic nullcline hµ (z) :=
1 + ((µ + 1/2)/z)2 + (µ + 1/2)/z
is strictly increasing on
z
z
(0, ∞), and fµ (z) ∼ 2(µ+1) < 2µ+1
∼ hµ (z) as z → 0+ . At any hypothetical first crossing
fµ (z0 ) = hµ (z0 ), we would have fµ′ (z0 ) = 0 < h′µ (z0 ), contradicting (fµ − hµ )′ (z0 ) ≥ 0.
Hence fµ (z) < hµ (z) and fµ′ (z) > 0 for all z > 0 and µ ≥ 0.

Because the ratio (42) equals γ at r = 1 (where M R(1) = 0) and is strictly decreasing on
(0, 1], we obtain M R(r) = Mr [j1 (a·)] + γMr [i1 (b·)] < 0 for all r ∈ (0, 1), proving (3). Moreover,
2 (a)
evaluating (42) at r = 1 gives γ < ab2ji11(b)
, and monotonicity of j1 (ar)/i1 (br) yields
aj2 (ar)
a2 j1 (ar) 1 + j3 (ar)/j1 (ar)
a2 j1 (ar)
a2 j1 (a)
= 2
·
> 2
≥ 2
>γ
bi2 (br)
b i1 (br) 1 − i3 (br)/i1 (br)
b i1 (br)
b i1 (b)
for every r ∈ (0, 1], proving y(r) = ar j2 (ar) − γ rb i2 (br) > 0 on (0, 1].
1
Lemma 5.2 (Elementary Tension-to-Curvature Bound). For every d ≥ 2, τ > 0, σ ∈ (− d−1
, 1),
and every r ∈ (0, 1]:

1. If τ > 75 a2 , then (d + 2)y(r) < τ R(r).
2. If 0 < τ ≤ 75 a2 , then (d + 2)y(r) < 32 τ R(r) and r2 y(r) < 34 R(r).
d+2
2
2
Proof. Using d+2
r aj2 (ar) = a (j1 (ar) + j3 (ar)) and r bi2 (br) = b (i1 (br) − i3 (br)), for any
constant θ > 0 we have


i3 (br) 
j3 (ar) 
j1 (ar) + γ θτ + b2 1 −
i1 (br), (43)
θτ R(r) − (d + 2)y(r) = θτ − a2 1 +
j1 (ar)
i1 (br)
i2 (br)
where 1 − i3 (br)/i1 (br) = d+2
br i1 (br) > 0, so the γ-term is strictly positive. By Lemma 3.2(2),
13
7 2
13 2
1 + jj31 (ar)
(ar) ≤ 10 . Setting θ = 1 immediately proves (1) whenever τ > 5 a > 10 a .
4

7 2
a
Now assume 0 < τ ≤ 57 a2 . By Lemma 3.4, d+2−a
2 < τ ≤ 5 a , which rearranges to
7
a2 < 12
(d + 2). For every r ∈ (0, 1], Lemma 3.1(2) gives
(d/2)

r2 y(r) = arj2 (ar) − γbri2 (br) < arj2 (ar) = xj

(d/2)

(ar) j1 (ar) < xj

(a) j1 (ar),

7
and since a2 < 12
(d + 2) and d ≥ 2,
(d/2)

xj

(a) <

a2
2a2

(d + 2) − d+4

<

7
7/12
7/12
21
3
12 (d + 2)
=
≤
7
7 = 29 < 4 .
7(d+2)
1 − 6(d+4)
1 − 36
(d + 2) − 6(d+4)

As j1 (ar) < R(r), this proves r2 y(r) < 34 R(r).
13 2
13 2
It remains to prove (d + 2)y(r) < 23 τ R(r) for 0 < τ ≤ 75 a2 . If τ ≥ 15
a , then 32 τ ≥ 10
a ≥
j3 (ar)
3
13 2
2
a (1 + j1 (ar) ), so (43) with θ = 2 is strictly positive. Assume therefore that 0 < τ < 15 a , and
set
 13 
τ
a2
a2
t := 2 ∈ 0,
,
u :=
,
x :=
< u.
a
15
d+2
d+4
u
t
t
1
From Lemma 3.4, t > 1−u
, equivalently u < 1+t
. In particular, x < u < 1+t
< 13
28 < 2 and

2
−1
b
13
d/2 Γ(d/2 + 2)
> 0.
d+4 = (1 + t)x < t < 15 < 1. Let cd := 2

11


j ′ (a)

 From c2d a =

P∞

m=0

(−1)m (m+1)(a2 /4)m
m+2
a2
, consecutive terms satisfy ratio (m+1)
2 2(d+2m+4) < 1
m!(d/2+2)m

because a2 < 12 (d + 2), so truncating the alternating series at m = 1 gives
j2′ (a)
a2
>1−
= 1 − x > 0.
cd a
d+4
i′ (b)

(m+1)(b2 /2)m
m+1
m=0 m! Qm−1 (d+4+2k) , every coefficient satisfies m! 2m ≤ 1 (with strict inequalk=0
Q
b2
m
ity 38 < 1 at m = 2) and m−1
k=0 (d + 4 + 2k) ≥ (d + 4) , while d+4 = (1 + t)x < 1. Termwise

 For c2d b =

P∞

comparison with the geometric series gives
∞

X
m
i′2 (b)
1
<
(1 + t)x =
.
cd b
1 − (1 + t)x
m=0

t
1
Combining these two bounds with (39) and x < 1+t
(so 1 − x > 1+t
and 1 − (1 + t)x >
1 − t > 0) yields

(1 − x) 1 − (1 + t)x
b
a2 j2′ (a)/(cd a)
1−t
γ > 2 ′
>
.
(44)
>
a
b i2 (b)/(cd b)
1+t
(1 + t)2

 For the r-dependent series, because a2 r2 ≤ a2 < 21 (d + 2), the alternating terms in j1 (ar)
and j2 (ar) strictly decrease in magnitude. Truncating j2 from above at m = 2 and j1 from
2
a4
t
below at m = 1, and using r2 ≤ 1, (d+4)(d+6)
< x2 , 1 − r 4x > 78 > 0, and u < 1+t
, we
obtain for every r ∈ (0, 1]:

(d + 2) ar j2 (ar) − 32 τ j1 (ar)
cd (d+2) 3
a r
2


3
r2 3
r4 a4
< 1− t +
tu − x +
2
2 2
8(d + 4)(d + 6)


3
3
r2 x
r2 x
3
3t2
< 1 − t + tu −
1−
<1− t+
.
2
4
2
4
2
4(1 + t)


 Retaining only the m = 0 terms of the all-positive series for i1 (br) and i2 (br) yields, for
every r ∈ (0, 1],
3
b
b2 + 32 τ
5
2 τ i1 (br) + (d + 2) r i2 (br)
>
= 1 + t.
2
cd (d+2) 2
a
2
a br
2

Combining these estimates with (44), we obtain for every r ∈ (0, 1]:

 

3
1−t
5
3
3t2
2 τ R(r) − (d + 2)y(r)
t
t
+
>
1
+
−
1
−
cd (d+2) 3
(1 + t)2
2
2
4(1 + t)
a r
2


2

2
t
6t
−
5
+
23
t 3t − 5t + 4
=

4(1 + t)2

=

48(1 + t)2

>0

(Lean theorems interior case2 quad identity and interior case2 quad pos).
′′

Proof of Theorem 1.4(1). Differentiating Hσ [R](r) from (9) using y ′ (r) = − R (r)+2y(r)
and
r

2(d−1)y
d
d−1 2
d−1
′
2
′
′′
′
′
= 2R R − 2 r Ry = 2R M R +
(σrR − R) yields
dr (R ) + r2 R
r


Cσ (d − 1)
τ (d − 1)y(r)
1 ′
Hσ [R](r) = −
y(r) R′′ (r) + 2y(r) + τ R′ (r) M R(r) +
σrR′ (r) − R(r) .
2
r
r
(45)

12


Note that σrR′ − R = −(1 − σ)rR′ − (R − rR′ ) = −(1 − σ)rR′ − r2 y < 0 (Lean theorem
exterior tension sign identity), while R′ (r) > 0, y(r) > 0, and M R(r) < 0 on (0, 1) by
Lemma 5.1. We distinguish two pointwise cases at each r ∈ (0, 1).
Pointwise Case A: R′′ (r) + 2y(r) ≥ 0. Every term on the right-hand side of (45) is nonpositive
and the tension terms are strictly negative, so Hσ′ [R](r) < 0.
Pointwise Case B: R′′ (r) + 2y(r) < 0. In unsplit form,

1 ′
Cσ (d − 1)
τ (d − 1)
Hσ [R](r) =
y(r) − (R′′ (r) + 2y(r)) + τ R′ (r)R′′ (r) −
R(r)y(r).
2
r
r
By (41), R′′ (r) + 3y(r) > 0, so 0 < −(R′′ (r) + 2y(r)) < y(r) and −R′′ (r) > 2y(r). By the exact
AM-GM square identity
2
(d + 2)2 − 4Cσ (d − 1) = d − 4 − 2σ(d − 1) ≥ 0
(46)
2

(Lean theorem am gm C nonneg), we have Cσ (d − 1) ≤ (d+2)
, whence
4
1 ′
y(r)
Hσ [R](r) <
2
r


(d + 2)2
′
y(r) − τ 2rR (r) + (d − 1)R(r) .
4

We conclude via the two cases of Lemma 5.2:
 If τ > 75 a2 , Lemma 5.2(1) gives (d + 2)y(r) < τ R(r), so


(d + 2)2
y(r) − τ 2rR′ (r) + (d − 1)R(r) < −τ
4


3d − 6
2rR′ (r) +
R(r) < 0,
4

as d ≥ 2 and rR′ (r) > 0.
 If 0 < τ ≤ 75 a2 , Lemma 5.2(2) gives both (d + 2)y(r) < 32 τ R(r) and r2 y(r) < 34 R(r).
Substituting rR′ (r) = R(r) − r2 y(r) gives 2rR′ (r) + (d − 1)R(r) = (d + 1)R(r) − 2r2 y(r) >
(d − 21 )R(r), and therefore


(d + 2)2
3(d + 2)
1
y(r) − τ 2rR′ (r) + (d − 1)R(r) < τ R(r)
− d−
4
8
2
5(d − 2)
=−
τ R(r) ≤ 0
8
(Lean theorem interior case b margin).
Thus Hσ′ [R](r) < 0 for all r ∈ (0, 1). Because M R(1) = 0, M R(r) < 0 on (0, 1), and
M R(0) = 0 (as R is odd and smooth at 0), Theorem 1.3 gives N [R](r) = (M R(r))2 + Hσ [R](r) ≥
Hσ [R](r) > Hσ [R](1) = N [R](1) for all r ∈ [0, 1), with strict inequality N [R](r) > Hσ [R](r) on
(0, 1).

6

Proof of Jump-Free C 2 Exterior Extensions: Theorem 1.4(2)
′

′

(1)
′
Recall c1 = R (1)+σ(d−1)R(1)
and c2 = R(1)−R
1+σ(d−1)
1+σ(d−1) > 0 (since 1 + σ(d − 1) > 0 and R(1) − R (1) =
y(1) > 0). We treat Regime I (c1 ≥ 0) and Regime II (c1 < 0) in turn.

13


6.1

Regime I: M -Harmonic Extension (c1 ≥ 0)

Whenever σ ∈ [0, 1), R′ (1) > 0 and R(1) > 0 guarantee c1 > 0, so Regime I covers all nonnegative
Poisson’s ratios as well as mild auxetic states. Define ρ̃(r) := c1 r + c2 r−σ(d−1) for r ≥ 1. Direct
evaluation at r = 1 gives
ρ̃(1+ ) = c1 + c2 = R(1),
ρ̃′ (1+ ) = c1 − σ(d − 1)c2 = R′ (1),


ρ̃′′ (1+ ) = σ(d − 1) 1 + σ(d − 1) c2 = σ(d − 1) R(1) − R′ (1) = R′′ (1− ),
so ρ̃ ∈ C 2 ([0, ∞)). Moreover, for every r ≥ 1,
y(r) =


ρ̃(r) − rρ̃′ (r)
= 1 + σ(d − 1) c2 r−2−σ(d−1) > 0,
2
r

and ρ̃′′ (r) = σ(d − 1)(1 + σ(d − 1))c2 r−2−σ(d−1) = σ(d − 1)y(r), so M ρ̃(r) ≡ 0 on [1, ∞).
To verify ρ̃′ (r) > 0 on [1, ∞): if σ ≤ 0, then −σ(d − 1) ≥ 0, c1 ≥ 0, and c2 > 0, so
′
ρ̃ (r) = c1 + (−σ(d − 1))c2 r−σ(d−1)−1 > 0 (if σ = 0, c1 = R′ (1) > 0). If σ ∈ (0, 1), then
ρ̃′ (1) = R′ (1) > 0 and ρ̃′′ (r) = σ(d − 1)y(r) > 0, so ρ̃′ (r) ≥ R′ (1) > 0.
Now differentiate N [ρ̃](r) = Hσ [ρ̃](r) (since M ρ̃ ≡ 0):
 The bending term Cσ (d − 1)y(r)2 ∝ r−4−2σ(d−1) has strictly negative exponent −4 − 2σ(d −
1) < −2 < 0 (since σ(d − 1) > −1), so its derivative is strictly negative for all r > 1.
 Since M ρ̃ ≡ 0, the tension derivative simplifies identically to
 


d
d−1 2
2τ (d − 1)y(r)
′ 2
τ (ρ̃ ) + 2 ρ̃
=
σrρ̃′ (r) − ρ̃(r)
dr
r
r

2τ (d − 1)y(r) 
=−
(1 − σ)rρ̃′ (r) + r2 y(r) < 0
r

(Lean theorem exterior tension sign identity).
Hence N [ρ̃]′ (r) < 0 for all r > 1 in Regime I.

6.2

Regime II: C 2 Power-Law Extension in the Strongly Auxetic Regime
(c1 < 0)

1
When c1 < 0, we necessarily have σ = −α ∈ (− d−1
, 0) with β := α(d − 1) ∈ (0, 1), and
′
R (1) < βR(1), so
R(1) − R′ (1)
> 1 − β > 0.
κ := β
R′ (1)

Define ρ̃ on [1, ∞) by ρ̃′ (r) = R′ (1)r−κ and ρ̃(1) = R(1). Then ρ̃′ (1+ ) = R′ (1) and ρ̃′′ (1+ ) =
−κR′ (1) = −β(R(1) − R′ (1)) = σ(d − 1)y(1) = R′′ (1− ), so ρ̃ ∈ C 2 ([0, ∞)), ρ̃′ (r) > 0, and
ρ̃′′ (r) < 0 for all r ≥ 1.
z(r)
Set z(r) := −ρ̃′′ (r) = κr ρ̃′ (r) > 0 and u(r) := y(r)
. Direct differentiation gives
z ′ (r) = −

κ+1
z(r),
r

y ′ (r) =

z(r) − 2y(r)
u(r) − 2
=
y(r),
r
r

ru′ (r)
= 1 − κ − u(r). (47)
u(r)

At r = 1, z(1) = −R′′ (1) = βy(1), so u(1) = β ∈ (0, 1) and 1 − κ − u(1) = 1 − κ − β < 0.
Whenever u(r) = β, u′ (r) < 0; hence u(r) cannot exceed β, and
0 < u(r) ≤ β < 1

and

y(r) > 0,
14

y ′ (r) < 0

for all r ≥ 1.

(48)


In particular, ρ̃(r) = r2 y(r) + rρ̃′ (r) = r2 y(r)(1 + u(r)
κ ).
Writing the bending part of N [ρ̃](r) as Q(z, y) = (1 + α)(z 2 + 3(d − 1)y 2 ) − α(z + (d − 1)y)2 =
2
z − 2βzy + (d − 1)(3 + α(4 − d))y 2 , differentiation along (47) yields the exact identity
r
N [ρ̃]′ (r) = (κ + 1)u(β − u) − neg1 − neg2 ,
2y(r)2
where (Lean theorem exterior power law deriv identity)

neg1 := (d − 1) 3 + α(4 − d) − αu (2 − u),
 2


u
2 u
neg2 := τ r
+ (d − 1) 1 +
.
κ
κ

(49)

(50)
(51)

Using (48):
 For d = 2 (α = β ∈ (0, 1)): since u ≤ α, (3 + 2α − αu)(2 − u) ≥ (3 + 2α − α2 )(2 − α) =
4 + (1 − α)(2 + 3α − α2 ) > 4, so neg1 > 4.
 For d ≥ 3: 3 + α(4 − d − u) = (3 − β) + α(3 − u) > 2 + 2α > 2 and 2 − u > 1, so
neg1 > 2(d − 1).
 For every d ≥ 2 and r ≥ 1, AM-GM gives

r

 2
d−1
u
+ (d − 1) ≥ 2τ u
.
neg2 > τ
κ
κ

(52)

We split into two exhaustive subcases according to κ.
Subcase IIa: κ ≤ 15 (for d = 2), or κ ≤ 8(d − 1) − 1 (for d ≥ 3). Since u ∈ (0, β)
2
and β < 1, u(β − u) ≤ β4 < 14 . Therefore (κ + 1)u(β − u) < 4 < neg1 (for d = 2) and
(κ + 1)u(β − u) < 2(d − 1) < neg1 (for d ≥ 3). Since neg2 > 0, (49) gives N [ρ̃]′ (r) < 0 for all
r > 1.
Subcase IIb: κ > 15 (for d = 2), or κ > 8(d − 1) − 1 (for d ≥ 3). Because R′ (1) =
j1 (a)qj + γi1 (b)qi > j1 (a)qj and (1 − σ)(d − 1) = d − 1 + β, the shear condition (25) yields

(d − 1 + β) R(1) − R′ (1) = b2 j1 (a)qj − γa2 i1 (b)qi < b2 j1 (a)qj < b2 R′ (1),
whence
κ=β

R(1) − R′ (1)
β
b2
d+2+τ
2
<
b
<
<
.
′
R (1)
d−1+β
d
d

Substituting the Subcase IIb threshold for κ yields
τ > 26

(d = 2),

τ > 8d2 − 10d − 2

(d ≥ 3).

(53)

Next, we claim that

−Mj > min 1,

a2
d+1
(d/2)

Indeed, if a2 ≥ d + 1 (with a < p1,1 ), then xj
(d/2)
a2 − s(d − 1)xj
(a) > a2 − d ≥ 1.


>

τ
.
b2

(54)

(a) < 1 and s(d − 1) < d, so −Mj =

If a2 < d + 1, then D

2
2L (a ) in (30) is strictly decreasing
2
(d/2)
a2
on (0, d + 1] with D2L (d + 1) > d + 1 by Lemma 3.2(1), so xj
(a) < D2La(a2 ) < d+1
and hence
a2
a2
2
2
2
d
−Mj > a − d d+1 = d+1 . Because a b = ω1 (B ; τ, σ) > τ (d + 1) (Lemma 3.4), we have both
τ
τ
a2
τ
d+1 > b2 and 1 > a2 +τ = b2 , proving (54).

15


j1 (a)
Mi
Using β < 1, R′ (1) > γi1 (b)qi , γi
= −M
, Mi < b2 < d + 2 + τ , and (54), we obtain
j
1 (b)

1
R(1)
j1 (a) + γi1 (b)
=
κ< ′
<
R (1)
γi1 (b)qi
qi


Mi
1
b4
τ + (d + 2 + τ )2
1+
<
1+
<
.
−Mj
qi
τ
τ qi

(55)

By the Riccati subsolution (Lemma 3.3 at ν = d/2) and b2 > τ ,
r
(d + 2)2 d
(d/2)
qi = 1 + x i
(b) > τ +
− .
4
2
Under the tension thresholds (53):
√
√
 For d = 2 (τ = 26 + x, x > 0): squaring τ + 4 > 1 + 45 τ reduces to (9τ + 75)2 − 1600τ =
√
81x2 + 3962x + 53881 > 0, proving qi > 45 τ (Lean theorem subcase iib qi d2 pos).
Substituting into (55), the target bound κ < 41/3 τ 2/3 follows from raising 5(τ + (4 + τ )2 ) <
4 · 41/3 τ 13/6 to the sixth power:
6
65536 τ 13 − 15625 τ + (4 + τ )2 > 0,
which holds for all τ ≥ 26 since 8τ 2 − 5(τ + (4 + τ )2 ) = 3τ (τ − 15) − 80 ≥ 778 > 0 and
65536τ 13 = 16τ (4τ 2 )6 > 64(4τ 2 )6 = (8τ 2 )6 (Lean theorem subcase iib poly d2 pos).
q
√
2
2
> d2 + 34 τ
 For d ≥ 3 (d = D + 3, τ = 8d − 10d − 2 + x, x > 0): squaring τ + (d+2)
4
reduces to (7τ + 16d + 16)2 − 144d2 τ > (7τ )2 − 144d2 τ = τ (248D2 + 998D + 664 + 49x) > 0,
√
proving qi > 34 τ (Lean theorem subcase iib qi ge3). Substituting into (55), κ <
(4(d − 1))1/3 τ 2/3 follows from
729(d − 1)2 τ 13 − 256 τ + (d + 2 + τ )2

6

> 0,

which holds universally via 729(d − 1)2 τ 13 > 729 · 64τ 12 = (6τ 2 )6 > (3(τ + (d + 2 + τ )2 ))6 =
729(τ + (d + 2 + τ )2 )6 > 256(τ + (d + 2 + τ )2 )6 , since 2τ 2 − (τ + (d + 2 + τ )2 ) = (τ − (2d +
5))τ − (d + 2)2 ≥ (2d + 5)2 − (d + 2)2 > 0 (Lean theorem subcase iib poly ge3 pos).
q
Hence in all dimensions d ≥ 2 in Subcase IIb, κ < (4(d−1))1/3 τ 2/3 , i.e., κ < 2τ d−1
κ . Combining
with (52), u(β − u) < 14 < neg1 , and β − u < 1, equation (49) gives
r
1
N [ρ̃]′ (r) = κu(β − u) + u(β − u) − neg1 − neg2 < κu + − neg1 − 2τ u
2y(r)2
4

r

d−1
<0
κ

for all r > 1. This completes the proof of Theorem 1.4(2).

7

Proof of Theorem 1.1: Main Isoperimetric Theorem and
Rigidity

Proof of Theorem 1.1. Let Ω ⊂ Rd (d ≥ 2) be a bounded smooth domain, τ > 0, and σ ∈
1
(− d−1
, 1). Under a homothety Ω 7→ λΩ (λ > 0), the free-plate Rayleigh quotient scales as
ω1 (λΩ; τ, σ) = λ−4 ω1 (Ω; λ2 τ, σ).
Choosing λ > 0 so that |λΩ| = |Bd | and replacing τ by λ2 τ > 0, we may assume without loss of
generality that |Ω| = |Bd | (so Ω∗ = Bd ).

16


Let R(r) = j1 (ar)+γi1 (br) be the ℓ = 1 fundamental radial eigenfunction of Bd (Theorem 1.2),
and let ρ̃ ∈ C 2 ([0, ∞)) be the jump-free strictly increasing radial extension constructed in
Theorem 1.4. For k = 1, . . . , d, define
uk (x) := ρ̃(|x|)

xk
|x|

(x ∈ Rd \ {0}),

uk (0) := 0.

Near x = 0, R(r)/r is an even real-analytic function of r, so uk ∈ C ∞ (Bd ). Across |x| = 1, since
ρ̃ ∈ C 2 ([0, ∞)) has matching values, first derivatives, and second derivatives at r = 1, we have
uk ∈ C 2 (Rd ); hence uk |Ω ∈ H 2 (Ω).
R
By Brouwer’s fixed-point theorem applied to the continuous vector field F (p) := Ω ρ̃(|x −
x−p
dx on a closed ball containing the convex hull of Ω (as in [8], ρ̃(r) > 0 for r > 0 forces
p|) |x−p|
F (p) to point strictly inward onRthe boundary of the ball), there exists p0 ∈ Rd with F (p0 ) = 0.
Translating Ω by −p0 , we have Ω uk (x) dx = 0 for all k = 1, . . . , d.
Since each uk is an admissible trial function in (3),
ω1 (Ω; τ, σ)

d Z
X
k=1

2

uk (x) dx ≤

Ω

d Z 
X
k=1


(1 − σ)|D2 uk |2 + σ(∆uk )2 + τ |∇uk |2 dx.

(56)

Ω

P
P
At any x ̸= 0 with r = |x|, directly dk=1 uk (x)2 = ρ̃(r)2 , dk=1 |∇uk (x)|2 = (ρ̃′ (r))2 + d−1
ρ̃(r)2 ,
r2
P
and ∆uk (x) = (ρ̃′′ (r) − (d − 1)y(r)) xrk , so dk=1 (∆uk (x))2 = (ρ̃′′ (r) − (d − 1)y(r))2 . By O(d)P
invariance of dk=1 |D2 uk (x)|2 , evaluating at x = (r, 0, . . . , 0) yields ∂11 u1 = ρ̃′′ , ∂ii u1 = −y
(2
i ≤ d), ∂1k uk = ∂k1 uk = −y (2 ≤ k ≤ d), with all remaining second derivatives zero, giving
P≤
d
2
2
2
2
′′
k=1 |D uk (x)| = (ρ̃ (r)) + 3(d − 1)y(r) . Hence the right-hand integrand in (56) equals
N [ρ̃](r) identically:
Z
Z
ρ̃(|x|)2 dx ≤

ω1 (Ω; τ, σ)
Ω

N [ρ̃](|x|) dx.

(57)

Ω

Using |Ω \ Bd | = |Bd \ Ω| and Theorem 1.4, Weinberger’s mass rearrangement gives
Z
Z
Z


N [ρ̃](|x|) − N [ρ̃](1) dx
N [ρ̃](|x|) dx −
N [ρ̃](|x|) dx =
Ω\Bd
Ω
Bd
Z


−
N [ρ̃](|x|) − N [ρ̃](1) dx ≤ 0,
Bd \Ω
Z
Z
Z


ρ̃(|x|)2 dx −
ρ̃(|x|)2 dx =
ρ̃(|x|)2 − ρ̃(1)2 dx
Ω
Bd
Ω\Bd
Z


−
ρ̃(|x|)2 − ρ̃(1)2 dx ≥ 0.

(58)

(59)

Bd \Ω

Combining (57), (58), and (59) with the fact that uk |Bd are ℓ = 1 eigenfunctions for ω1 (Bd ; τ, σ)
(Theorem 1.2), we obtain
R
R
N [ρ̃](|x|) dx
N [ρ̃](|x|) dx
Ω
B
Rd
= ω1 (Bd ; τ, σ).
ω1 (Ω; τ, σ) ≤ R
≤
2 dx
2 dx
ρ̃(|x|)
ρ̃(|x|)
Ω
Bd
Finally, because N [ρ̃](r) − N [ρ̃](1) and ρ̃(r)2 − ρ̃(1)2 are strictly nonzero for every r ̸= 1, equality
ω1 (Ω; τ, σ) = ω1 (Bd ; τ, σ) forces equality in both (58) and (59), hence |Ω \ Bd | = |Bd \ Ω| = 0.
Consequently, the open sets Ω \ Bd and Bd \ Ω have Lebesgue measure zero and are therefore
empty, so Ω ⊂ Bd and Bd ⊂ Ω. Since Ω and Bd are smoothly bounded open sets (each equals
the interior of its closure), it follows that Ω = Bd up to the initial translation and scaling.

17


8

Formal Algebraic Verification and Companion Artifacts

No proof step in this manuscript depends on an undisplayed computer certificate: every analytical
estimate and algebraic identity in Sections 2 through 7 is written out in full above and can
be verified directly by hand. As an independent mechanical check, all algebraic identities and
universal polynomial positivity inequalities appearing in the proof are formalized in a public
MIT-licensed repository at
https://github.com/lluiseriksson/chasman-free-plate-isoperimetric.
Specifically, the companion artifacts comprise:
 Lean 4.36.0 mechanization: The standalone Init-only files ChasmanFreePlate.lean
and AuditAxioms.lean (in lean/) mechanize all 27 algebraic identities and universal
polynomial positivity theorems used in the proof (Table 1). They build cleanly with
warnings treated as errors, zero sorry, zero admit, zero native decide, and axioms strictly
confined to propext and Quot.sound (no Classical.choice). The classical analytic
Bessel properties (Hadamard products, recurrence relations, Riccati ODE comparison, and
alternating-series remainders) are proved analytically in Sections 3 through 5 rather than
formalized in Lean.
 Exact zero-float rational verification (verify zero float.py in verify/): self-audits
its Python AST to enforce zero floating-point literals, calls, or imports, and verifies all
algebraic identities in exact arbitrary-precision Z and Q.
 50-digit arbitrary-precision cross-checks and adversarial tests (hp check.py in
verify/ and test chasman.py in tests/): solve the exact Bessel secular equation at
50 decimal digits across d ∈ {2, 3, 4, 10, 25, 50} and extreme tension and auxetic regimes,
confirming strict interior monotonicity, the exact upward jump (10) of the linear extension,
and strict exterior monotonicity of our C 2 extensions in Regimes I and II.

Table 1: Algebraic identities and universal polynomial positivity results in the proof and their
corresponding Init-only Lean 4.36.0 theorems (lean/ChasmanFreePlate.lean).
Location

Algebraic Identity / Positivity Inequality

Lean 4.36.0 Theorem(s)

Eq. (2)
Theorem 1.3
Lemma 3.2
Lemma 3.3
Eq. (38)
Lemma 5.2(2)
Theorem 1.4(1)
Section 6
Section 6 (IIb)

Coercivity decomposition of bending density
Square completion & jump σ 2 (d − 1)2 y 2 > 0
3
Two-level Rayleigh p21,1 > d+1, j3 /j1 ≤ 10
Riccati square 2(S − m)S − (S 2 − m2 ) = (S − m)2
Perfect-square slope identity at σ = 1
Case 2 quadratic t(3t2 − 5t + 4) > 0
AM-GM 4Cσ (d − 1) ≤ (d + 2)2 & Case B margin
Regime I tension sign & Regime II Q′ derivative
qi lower bounds & sixth-power chains (d ≥ 2)

coercivity decomp
completion of square, chasman jump pos
two level rayleigh *, j3 over j1 *
riccati subsolution square
w1 perfect square *
interior case2 quad *
am gm C nonneg, interior case b margin
exterior tension *, exterior power law *
subcase iib qi *, subcase iib poly *

References
[1] M. S. Ashbaugh and R. D. Benguria, On Rayleigh’s conjecture for the clamped plate and its
generalization to three dimensions, Duke Mathematical Journal 78 (1995), 1 to 17.
[2] L. M. Chasman, An isoperimetric inequality for fundamental tones of free plates, Communications in Mathematical Physics 303 (2011), 421 to 449.
[3] L. M. Chasman, An isoperimetric inequality for fundamental tones of free plates with nonzero
Poisson’s ratio, Applicable Analysis 95(8) (2016), 1700 to 1735 (arXiv:1412.4152).
18


[4] E. T. Kornhauser and I. Stakgold, A variational theorem for ∇2 u+λu = 0 and its application,
Journal of Mathematics and Physics 31 (1952), 45 to 54.
[5] F. W. J. Olver, A. B. Olde Daalhuis, D. W. Lozier, B. I. Schneider, R. F. Boisvert, C. W. Clark,
B. R. Miller, B. V. Saunders, H. S. Cohl, and M. A. McClain (eds.), NIST Digital Library of
Mathematical Functions, https://dlmf.nist.gov/, Chapter 10 (Bessel Functions).
[6] G. Szegő, Inequalities for certain eigenvalues of a membrane of given area, Journal of Rational
Mechanics and Analysis 3 (1954), 343 to 356.
[7] G. N. Watson, A Treatise on the Theory of Bessel Functions, 2nd ed., Cambridge University
Press, Cambridge, 1944.
[8] H. F. Weinberger, An isoperimetric inequality for the N -dimensional free membrane problem,
Journal of Rational Mechanics and Analysis 5 (1956), 633 to 636.

19
