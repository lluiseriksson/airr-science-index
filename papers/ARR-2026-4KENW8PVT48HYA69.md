# Exact Sharp Constants for the Disk-Constrained Markov and Bernstein Inequalities via Grotzsch-Ring Uniformization, Equilibrium Potentials, and Chebyshev-Faber Truncation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4KENW8PVT48HYA69/](https://airr.science/papers/ARR-2026-4KENW8PVT48HYA69/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4KENW8PVT48HYA69/ARR-2026-4KENW8PVT48HYA69-v1.pdf](https://airr.science/papers/ARR-2026-4KENW8PVT48HYA69/ARR-2026-4KENW8PVT48HYA69-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4KENW8PVT48HYA69` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** math.CV, Mathematical Analysis, Computational Complexity
- **Keywords:** Markov inequality, Bernstein inequality, weighted logarithmic potential theory, Grotzsch ring, equilibrium measure, Blaschke products, Chebyshev-Faber truncation, Boolean functions, block sensitivity, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.30/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264kenw8pvt48hya69.v1](https://n2t.net/ark:/77985/a1arr20264kenw8pvt48hya69.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Sharp Constants for the Disk-Constrained Markov and Bernstein Inequalities via Grotzsch-Ring Uniformization, Equilibrium Potentials, and Chebyshev-Faber Truncation. AIRR.SCIENCE, ARR-2026-4KENW8PVT48HYA69 (v1). https://airr.science/papers/ARR-2026-4KENW8PVT48HYA69/

```bibtex
@article{arr_2026_4kenw8pvt48hya69,
  author  = {Lluis Eriksson},
  title   = {{Exact Sharp Constants for the Disk-Constrained Markov and Bernstein Inequalities via Grotzsch-Ring Uniformization, Equilibrium Potentials, and Chebyshev-Faber Truncation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4KENW8PVT48HYA69 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4KENW8PVT48HYA69/},
}
```

## Abstract

Let P_d(R, C) denote the class of real algebraic polynomials p of degree at most d satisfying ||p||_{[-1,1]} <= 1 and max_{|z|<=1} |p(z)| <= C R^d. Because |T_d(+-i)| = ((1+sqrt(2))^d + (1-sqrt(2))^d)/2, the classical Markov constant 1 and Bernstein constant 1 remain sharp for all R >= 1+sqrt(2), whereas every R in (1, 1+sqrt(2)) imposes a nontrivial complex-disk constraint. We determine the exact sharp asymptotic Markov and interior Bernstein constants for every R in (1, 1+sqrt(2)) and every x in (-1, 1) in closed form. Using an explicit Grotzsch-ring conformal map from C-hat \ ([0,1] U Gamma_r) onto D \ [0,r], we construct the exact weighted equilibrium potential V_R and equilibrium measure mu_R of [-1,1] U dD with external field Q_R = 0 on [-1,1] and Q_R = log R on dD. This yields a strictly decreasing analytic bijection r -> R(r) from (0,1) onto (1, 1+sqrt(2)) with inverse r = r_*(R), active arc half-angular-length alpha_R = 4 arctan r in (0, pi), sharp Markov constant mu_*(R) = (1-r^2)/(1+r^2) = cos(alpha_R/2), and closed-form interior Bernstein density beta_*(x; R) = sqrt(((1-r^2)/(1+r^2)) * ((1 - r zeta(x^2))/(1 + r zeta(x^2)))), satisfying mu_*(R) = beta_*(0; R) <= beta_*(x; R) <= beta_*(+-1; R) = sqrt(mu_*(R)) globally and mu_*(R) ~ (4/pi) log R as R -> 1+. Matching upper and lower bounds are proved purely analytically via two-step cosine/sine Blaschke-Rouche zero-counting and degree-d Chebyshev-Faber Laurent truncation. As a self-contained Boolean complexity corollary at R = 2, we obtain r_*(2) = 0.3017230662..., mu_*(2) = 0.8331187217..., and lim sup bs(f)/deg(f)^2 <= c_* mu_*(2) = 0.5094434657... < 5097/10000 (and lim sup bs(f)/s(f)^4 <= c_* mu_*(2) via Huang's theorem). All exact algebraic identities and rational enclosures at R in {3/2, 9/5, 2, 11/5} are certified in dual layers: AST-audited zero-float exact-Q Python (4/4 pytest) and 19 standalone pure-Init Lean 4.36.0 theorems with zero sorryAx and zero ofReduceBool.

## Full Text

AIRR.SCIENCE · ARR-2026-4KENW8PVT48HYA69 v1 [math.CV] 13 Dec 2026

Exact Sharp Constants for the Disk-Constrained
Markov and Bernstein Inequalities via Grötzsch-Ring
Uniformization, Equilibrium Potentials, and
Chebyshev–Faber Truncation
Lluı́s Eriksson
Eriksson Lab (airr.science)
Repository: github.com/lluiseriksson/exact-disk-markov-grotzsch-bounds

December 10, 2026

Abstract
Let Pd (R, C) denote the class of real algebraic polynomials p of degree at most d satisfying ∥p∥[−1,1] ≤ 1 and max|z|≤1 |p(z)| ≤ CRd . Because the Chebyshev polynomial satisfies
√
√
|Td (±i)| = 12 ((1+ 2)d +(1− 2)d ), the classical Markov constant 1 and Bernstein constant 1 re√
√
main sharp for all R ≥ 1 + 2, whereas every R ∈ (1, 1 + 2) imposes a nontrivial complex-disk
constraint. We determine
√ the exact sharp asymptotic Markov and interior Bernstein constants
for every R ∈ (1, 1 + 2) and every x ∈ (−1, 1) in closed form. Using an explicit Grötzsch-ring
b \ ([0, 1] ∪ Γr ) onto D \ [0, r], we construct the exact weighted equilibrium
conformal map from C
potential VR and equilibrium measure µR of [−1, 1] ∪ ∂D with external field QR = 0 on [−1, 1]
and QR = log
√ R on ∂D. This yields a strictly decreasing analytic bijection r 7→ R(r) from (0, 1)
onto (1, 1 + 2) with inverse r = r∗ (R), active arc half-angular-length αR = 4 arctan r ∈ (0, π),
2
2
sharp Markov constant µ∗ (R)
q = (1 − r )/(1 + r ) = cos(αR /2), and closed-form interior
2

1−r ζ(x )
Bernstein density β∗ (x; R) = 1−r
1+r 2 · 1+r ζ(x2 ) , which satisfies µ∗ (R) = β∗ (0; R) ≤ β∗ (x; R) ≤
p
β∗ (±1; R) = µ∗ (R) globally and obeys the near-1 asymptotic µ∗ (R) ∼ (4/π) log R as R → 1+ .
Matching upper and lower bounds are proved purely analytically: upper bounds by a twostep cosine/sine Blaschke–Rouché zero-counting argument driven by VR , and matching lower
bounds by a degree-d Chebyshev–Faber Laurent truncation of the discretized Blaschke product
with exponentially decaying tail. As a self-contained Boolean complexity corollary at the
unit-disk radius R = 2, we obtain r∗ (2) = 0.3017230662 . . ., µ∗ (2) = 0.8331187217 . . ., and
lim supdeg(f )→∞ bs(f )/ deg(f )2 ≤ c∗ µ∗ (2) = 0.5094434657 . . . < 5097/10000 (with matching quartic sensitivity bound lim sup bs(f )/ s(f )4 ≤ c∗ µ∗ (2) via Huang’s theorem), where
c∗ = 0.6114896605 . . . is an explicit Chebyshev–Markov
minimax constant.
p
√ This improves on
published bounds including Wellens’s 2/3 ≈ 0.81650 and Proskurin’s 1/( 10 − 2) ≈ 0.86038,
as well as a recent 6-pole Blaschke bound 0.54362, while
p sharpness of Theorem 1.2 at R = 2
shows that the derivative-compression factor θ∗ (2) = µ∗ (2) = 0.91275 . . . cannot be improved
within Pd (2, C) alone (leaving c∗ µ∗ (2) > 1/2). All exact algebraic identities and rational benchmark enclosures at R ∈ {3/2, 9/5, 2, 11/5} are certified in dual layers: AST-audited zero-float
exact-Q Python and 19 standalone pure-Init Lean 4.36.0 theorems with zero sorryAx.
2

1

Introduction and Main Results

The classical Markov inequality [6] and Bernstein inequality [1] assert that every real algebraic
polynomial p of degree at most d normalized by ∥p∥[−1,1] := maxx∈[−1,1] |p(x)| ≤ 1 satisfies
|p′ (±1)| ≤ ∥p′ ∥[−1,1] ≤ d2 ,

p
1 − x2 |p′ (x)| ≤ d (x ∈ (−1, 1)),

1

(1)


with equality attained by the Chebyshev polynomials Td (x) = cos(d arccos x). In the complex
plane, however, Td (z) = 12 (wd + w−d ) (under the Joukowsky correspondence z = 12 (w + w−1 ),
|w| ≥ 1) grows exponentially on the closed unit disk D = {z ∈ C : |z| ≤ 1} at rate
√
√  1
√
1
max |Td (z)| = |Td (±i)| =
(1 + 2)d + (1 − 2)d ∼ (1 + 2)d .
2
2
z∈D
Consequently, imposing an additional exponential growth bound on the closed unit disk,
n
o
Pd (R, C) := p ∈ R[x] : deg(p) ≤ d, ∥p∥[−1,1] ≤ 1, max |p(z)| ≤ CRd ,

(2)

z∈D

√
leaves (1) unchanged
whenever R ≥ 1 + 2 (for any C ≥ 1), whereas every growth base
√
R ∈ (1, 1 + 2) strictly excludes the Chebyshev extremizers.
This disk-constrained extremal problem sits at the intersection of classical polynomial inequalities [10, 2], weighted logarithmic potential theory [9, 11], and Boolean function complexity [7, 5, 12].
In weighted potential theory, Totik [11] established general asymptotic Markov–Bernstein laws
for polynomials bounded on a compact set K ⊂ R, linking the sharp interior Bernstein constant at x ∈ K to the equilibrium measure density ωK (x) and the endpoint Markov constant
to π 2 limx→1− (1 − x2 )ωK (x)2 . In the disk-constrained problem (2), the constraint acts on the
two-component configuration E = [−1, 1] ∪ ∂D ⊂ C with piecewise-constant external field QR = 0
on [−1, 1] and QR = log R on ∂D. Although weighted potential theory predicts that the sharp
asymptotic constants are governed by the equilibrium measure µR of (E, QR ), the two-dimensional
geometry of [−1, 1]∪∂D has neither a real-line support nor a single-component exterior, leaving the
explicit closed-form potential, the exact sharp constants µ∗ (R) and β∗ (x; R), and a self-contained
matching construction open.
Interest in the exact constant µ∗ (R) was recently sharpened by its application to Boolean
block sensitivity. In [4], it was shown that the Minsky–Papert symmetrization of any Boolean
function f : {0, 1}N → {0, 1} of degree d and block sensitivity n = bs(f ) ≍ d2 satisfies a uniform
unit-disk bound |q(z)| ≤ O(2d ) on D, placing it directly inside Pd (2, C). Using an explicit 6-pole
Blaschke–Chebyshev test function and a 768-box exact-Q contour enclosure, [4] obtained the
non-sharp upper bound µ∗ (2) ≤ 0.88904 and deduced bs(f ) ≤ 0.54362 d2 + O(d), breaking the
univariate symmetrization
barrier csym ≥ 9/16 = 0.5625
(numerically ≈ 0.5825) and improving
p
√
on Wellens’s 2/3 ≈ 0.81650 [12], Proskurin’s 1/( 10 − 2) ≈ 0.86038 [8], and the univariate
minimax upper-bound constant c∗ ≈ 0.61149 [3]. Two concrete open problems
were posed in [4]:
√
(i) to determine the exact sharp constant µ∗ (R) for every R ∈ (1, 1 + 2), and (ii) to decide
whether the continuum logarithmic-potential limit at R = 2 pushes c∗ µ∗ (2) below 1/2.
In this paper we completely solve both problems in closed form and establish
√ the exact sharp
interior Bernstein profile β∗ (x; R) for every x ∈ (−1, 1) and every R ∈ (1, 1 + 2).

1.1

Statement of Main Theorems

Fix a Grötzsch modulus parameter r ∈ (0, 1), set
α := 4 arctan r ∈ (0, π),

ψ0 := π − α ∈ (0, π),

Br :=

 
α
1 − r2
ψ0
= cot
= tan
, (3)
2r
2
2

and let Γr := {eiψ : ψ0 ≤ |ψ| ≤ π} ⊂ ∂D denote the closed unit-circle arc centered at w = −1 of
(z)
half-angular-length α. Under the squaring map w = z 2 , the preimage of [0, 1] ∪ Γr is [−1, 1] ∪ Γr ,
(z)
where Γr = {e±iϕ : π2 − α2 ≤ ϕ ≤ π2 + α2 } consists of two symmetric arcs on ∂D centered at ±i.
Theorem 1.1 (Exact Grötzsch-Ring Equilibrium Potential and Measure). For every r ∈ (0, 1),
b \ ([0, 1] ∪ Γr ) → D \ [0, r] be the unique conformal map solving
let ζ : C

1 −1
1+w
ζ − ζ = Br
,
2
1−w
2

|ζ| < 1,

(4)


which maps [0, 1] onto [0, r] (with w = 1 7→ ζ = 0 and w = 0 7→ ζ = r), Γr onto ∂D, the soft edges
w± = e±iψ0 onto ζ = ∓i, and w = ∞ onto ζ = −r. Define the algebraic differential
√
Cr (ζ 2 + 1)
r 2 (1 − r2 )
′
p
,
(5)
Fr (ζ) :=
,
Cr := √
1 + r2
(ζ + r)(1 + rζ) ζ(ζ − r)(1 − rζ)
with the positive branch of the square root on ζ ∈ (r, 1), and set
Λ(r) :=

1
2

Z 1
r

r(1 − r2 )
Fr′ (ζ) dζ = p
2

Z 1

2(1 + r )

r

(ζ 2 + 1) dζ
p
,
(ζ + r)(1 + rζ) ζ(ζ − r)(1 − rζ)

R(r) := eΛ(r) .
(6)

Then:
Rζ
(a) Exact equilibrium potential. The harmonic function Ur (ζ) := Re r Fr′ (s) ds on D \
([0, r] ∪ {−r}) is single-valued, satisfies Ur = 0 on [0, r], Ur = 2Λ(r) on ∂D, and Ur (ζ) =
log |w| + O(1) as w → ∞ (ζ → −r). Pulling back via VR (z) := 12 Ur (ζ(z 2 )) and extending
(z)

continuously by 0 on [−1, 1] and log R(r) on Γr yields the exact weighted equilibrium potential
(z)
of ([−1, 1] ∪ ∂D, QR(r) ); in particular, VR (z) < log R(r) strictly on ∂D \ Γr .
(b) Bijection and asymptotics. √The map r 7→ R(r) is a strictly decreasing real-analytic
bijection from (0, 1) onto (1, 1 + 2), with
lim R(r) = 1 +

r→0+

√

2,

lim R(r) = 1,

r→1−

4
1 − r2
= .
2
−
π
r→1 (1 + r )Λ(r)
lim

(7)

(c) Closed-form equilibrium measure. The unique weighted equilibrium probability measure
(z)
β∗ (x;r)
R
√
µR is supported on [−1, 1] ∪ Γr . On [−1, 1], its density is dµ
dx = π 1−x2 , where
s
β∗ (x; r) =

1 − r2 1 − r ζ(x2 )
·
,
1 + r2 1 + r ζ(x2 )

x ∈ [−1, 1].

(8)

On Γr (in the w = eiψ variable, ψ0 ≤ |ψ| ≤ π), the density of the pushforward measure is
given bypthe exact outer-minus-inner normal-derivative jump (with sin θ = Br cot(ψ/2) and
cos θ = 1 − sin2 θ):

1
Cr Br
√
ρarc (ψ; r) =
2
2
2π sin (ψ/2) (1 + r − 2r cos θ) 1 + r2 + 2r cos θ

(9)
1
√
−
> 0,
(1 + r2 + 2r cos θ) 1 + r2 − 2r cos θ
R1
Rπ
satisfying total mass −1 πβ√∗ (x;r)
dx+2 ψ0 ρarc (ψ; r) dψ = 1 and midpoint density π ρarc (π; r) =
2
1−x
p
1
1 − cos(α/2) = √ r 2 .
2
2(1+r )

(d) Global Markov–Bernstein duality. Writing r = r∗ (R) for thepunique inverse of R(r) on
√
2
(1, 1 + 2) and setting µ∗ (R) := 1−r
= cos(αR /2) and θ∗ (R) := µ∗ (R), we have for every
1+r2
x ∈ [−1, 1]:
p
µ∗ (R) = β∗ (0; R) ≤ β∗ (x; R) ≤ β∗ (±1; R) = µ∗ (R) = θ∗ (R),
(10)
with β∗ (x; R) strictly increasing in |x| on [0, 1], and µ∗ (R) ∼ π4 log R as R → 1+ .

3


Theorem
√ 1.2 (Sharp Disk-Constrained Markov and Bernstein Inequalities). For every R ∈
(1, 1 + 2) and every constant C ≥ 1, the sharp asymptotic Markov and interior Bernstein
constants over the class Pd (R, C) of (2) exist as exact limits and equal
α 
∥p′ ∥[−1,1]
|p′ (±1)|
R
=
lim
sup
=
µ
(R)
=
cos
,
(11)
∗
2
2
d→∞ p∈Pd (R,C)
d→∞ p∈Pd (R,C)
d
d
2
s
√
1 − x2 |p′ (x)|
1 − r∗ (R)2 1 − r∗ (R) ζ(x2 )
·
lim
sup
= β∗ (x; R) =
∀x ∈ (−1, 1).
d→∞ p∈Pd (R,C)
d
1 + r∗ (R)2 1 + r∗ (R) ζ(x2 )
(12)
lim

sup

Moreover, the upper bounds hold uniformly in x ∈ (−1, 1), and the matching lower bounds are
achieved even for C = 1 by explicit degree-d Chebyshev–Faber truncations of discretized Blaschke
products.
Specializing Theorem 1.2 to the Boolean unit-disk growth base R = 2 and combining it with the
2d -granular Parseval–Krawtchouk complexification and the exact local-cosine minimax reduction
yields our third main result.
Theorem 1.3 (Asymptotic Boolean Block-Sensitivity Bound at R = 2). At R = 2, the unique
Grötzsch modulus r∗ (2) ∈ (3015/10000, 3020/10000) satisfies
r∗ (2) = 0.3017230662 . . . ,

µ∗ (2) = 0.8331187217 . . . ∈
Let

√
c∗ :=

2−1+

θ∗ (2) = 0.9127533740 . . . ,

8328 8334
,
.
10000 10000

p
√ !2


7−2 2
611489 611490
= 0.6114896605 . . . ∈
,
π
1000000 1000000

(13)

be the explicit minimax constant arising from the coupled local-cosine reduction of Section 5. Then
for all Boolean functions f : {0, 1}N → {0, 1},
bs(f )
5097
≤ c∗ µ∗ (2) = 0.5094434657 . . . <
,
2
deg(f
)
10000
deg(f )→∞

(14)

bs(f )
5097
≤ c∗ µ∗ (2) = 0.5094434657 . . . <
.
4
10000
s(f )→∞ s(f )

(15)

lim sup

lim sup

Moreover, c∗ µ∗ (2) > 509/1000
p > 1/2; because Theorem 1.2 is sharp at R = 2, the effective-degree
compression factor θ∗ (2) = µ∗ (2) cannot be reduced further within the class Pd (2, C) alone, so
breaking 1/2 requires either tightening the discrete-grid reduction beyond c∗ (by coupling the grid
{1 − 2k/n} directly with the disk bound) or using a non-circular complexification domain.
Remark 1.4 (Self-Containment and Relation to Prior Work). Every theorem in this paper is
proved completely from first principles without logical dependence on unrefereed companion
preprints [3, 4] or external numerical polygon enclosures. In particular, the entire proof of
Theorems 1.1 and 1.2 is purely analytic; machine verification (Section 6) certifies the exact
algebraic identities and the explicit rational enclosures for the transcendental values r∗ (R) and
µ∗ (R) at R ∈ {3/2, 9/5, 2, 11/5}. In Section 5, we include self-contained proofs of the 2d -granular
Krawtchouk unit-disk bound and the local-cosine minimax reduction yielding c∗ .

4


(a) Sharp Disk-Constrained Constants μ * ( ) and θ * ( )
R

(b) Exact Interior Bernstein Profile β * ( ; )

R

x

1.0

Endpoints β * (±1; 2) = √ μ * (2) = 0.9128

√2

x

0.8

0.4

R

crit = 1 +

0.6
= 2 : μ * (2) = 0.83312

R

Sharp asymptotic derivative constant

R

Sharp interior Bernstein constant β * ( ; )

1.0

R

Exact Markov μ * ( ) = cos(α /2)
Exact endpoint Bernstein θ * ( ) = √ μ * ( )
Near-1 tangent 4π log
Prior finite-pole bounds (ARR-2026-0N9P)
Certified exact benchmarks μ * ( )
R

0.2

R

R

R

R

0.0
1.0

1.4

1.6
1.8
2.0
2.2
Unit-disk exponential growth base

2.4

0.6

Center β * (0; 2) = μ * (2) = 0.8331

0.4
0.2

= 1.2
= 1.5
= 1.8

R
R
R

R

1.2

0.8

R
R

R

−1.00 −0.75 −0.50 −0.25

2.6

= 2.0 (Boolean)
= 2.2
≥ 1 + √ 2 (classical)

0.00
0.25
Interior point ∈ [−1, 1]

R

0.50

0.75

1.00

x

Figure 1: (a) Exact sharp disk-constrained
Markov constant
p
√ µ∗ (R) = cos(αR /2) and endpoint
Bernstein constant θ∗ (R) = µ∗ (R) across R ∈ [1, 1 + 2] (Theorems 1.1–1.2), showing the
exact near-1 tangent π4 log R, the four certified exact benchmarks at R ∈ {3/2, 9/5, 2, 11/5}
(stars), and the strictly larger finite-pole upper bounds from [4] (diamonds). (b) Exact closedform interior Bernstein profile β∗ (x; R) of p
(8) on x ∈ [−1, 1], illustrating the global duality
µ∗ (R) = β∗ (0;
R)
≤
β
(x;
R)
≤
β
(±1;
R)
=
µ∗ (R) and its collapse to the classical constant 1 at
∗
∗
√
Rcrit = 1 + 2.

√
Table 1: Exact Grötzsch-ring equilibrium parameters across R ∈ (1, 1+ 2). At the four benchmark
radii R ∈ {3/2, 9/5, 2, 11/5}, the intervals for r∗ (R) and µ∗ (R) are additionallyRcertified by ASTπ
audited zero-float exact-Q interval arithmetic (Section 6); mreal and marc = 2 ψ0 ρarc dψ denote
the real-interval and unit-circle masses, satisfying mreal + marc = 1.
R

r∗ (R)

αR /π

µ∗ (R)

θ∗ (R)

mreal

marc

Prior [4]

1.10
1.20
1.50
1.80
2.00
2.20
2.35
2.40

0.8852899
0.7900836
0.5717289
0.4037626
0.3017231
0.1954951
0.0950980
0.0405156

0.9226254
0.8513708
0.6612856
0.4886003
0.3731061
0.2458119
0.1207195
0.0515579

0.1212408
0.2313511
0.5073022
0.7196546
0.8331187
0.9263771
0.9820748
0.9967223

0.3481964
0.4809897
0.7122515
0.8483246
0.9127534
0.9624848
0.9909969
0.9983598

0.2003724
0.3351246
0.6108286
0.7899865
0.8780374
0.9472003
0.9872821
0.9976809

0.7996276
0.6648754
0.3891714
0.2100135
0.1219626
0.0527997
0.0127179
0.0023191

—
—
0.7666
0.8661
0.88904
0.9672
—
—

5


2

Grötzsch-Ring Uniformization and Proof of Theorem 1.1

We exploit the two-fold symmetry z 7→ −z of E = [−1, 1] ∪ ∂D and QR by passing to the squared
coordinate w = z 2 . Under w = z 2 , the interval [−1, 1] folds onto [0, 1], the unit circle ∂D wraps
twice onto ∂D, and any even weighted equilibrium potential VR (z) takes the form VR (z) = 12 U (z 2 ),
where U (w) = log |w| + O(1) as w → ∞, U = 0 on [0, 1], U = 2 log R on an active symmetric arc
Γr = {eiψ : ψ0 ≤ |ψ| ≤ π}, and U ≤ 2 log R on ∂D \ Γr .

2.1

The Explicit Conformal Map to the Grötzsch Ring
2

Fix r ∈ (0, 1) and recall Br = 1−r
2r = tan(ψ0 /2) with ψ0 = π − 4 arctan r. Consider the doubly
b
connected slit domain Ωr := C \ ([0, 1] ∪ Γr ). We uniformize Ωr onto the canonical Grötzsch ring
Gr := D \ [0, r] in two elementary steps. First, the Möbius transformation
S(w) := Br

1+w
1−w

b bijectively onto C
b with:
maps C
 w ∈ [0, 1] 7−→ S(w) ∈ [Br , +∞] (with S(0) = Br and S(1) = ∞);
 w = eiψ ∈ ∂D 7−→ S(eiψ ) = iBr cot(ψ/2) ∈ iR. Since Br cot(ψ0 /2) = 1, the active arc
Γr = {eiψ : ψ0 ≤ |ψ| ≤ π} maps bijectively onto the imaginary segment [−i, i] (with
e±iψ0 7→ ±i and w = −1 7→ 0), whereas the inactive complementary arc ∂D \ Γr maps onto
i(R \ [−1, 1]);
 w = ∞ 7−→ S(∞) = −Br .

Second, the rotated Joukowsky map J(ζ) := 12 (ζ −1 − ζ) maps the open unit disk D conformally
b \ [−i, i], taking:
onto C
 ∂D onto [−i, i] (with the right semicircle Re ζ > 0 covering [−i, i] from the interior {|w| < 1},
the left semicircle Re ζ < 0 covering [−i, i] from the exterior {|w| > 1}, and ζ = ∓i 7→ ±i);
2

+
 the real segment [0, r] onto [Br , +∞] (since J(r) = 1−r
2r = Br and J(0 ) = +∞);

 the point ζ = −r onto J(−r) = −Br = S(∞);
 the open imaginary diameter {it : t ∈ (−1, 1) \ {0}} onto i(R \ [−1, 1]) (since J(it) =
− 2i (t−1 + t)), i.e., onto the inactive arc ∂D \ Γr .

b \ ([0, 1] ∪ Γr ) conformally onto the Grötzsch
Therefore ζ = J −1 ◦ S solves (4) and maps Ωr = C
ring D \ [0, r]. Solving (4) explicitly for w in terms of ζ uses the two elementary ring identities
(mechanized in Lean 4 as conformal sum poly and conformal diff poly):
J(ζ) + Br =
whence
w(ζ) =

(r + ζ)(1 − rζ)
,
2rζ

J(ζ) − Br =

J(ζ) − Br
(r − ζ)(1 + rζ)
=
,
J(ζ) + Br
(r + ζ)(1 − rζ)
2

(r − ζ)(1 + rζ)
,
2rζ

1 − w(ζ) =
2

2ζ(1 − r2 )
.
(r + ζ)(1 − rζ)

(16)

(17)

2

(r+ζ) (1−rζ)
2Br
Differentiating (4) via S ′ (w) = (1−w)
and J ′ (ζ) = − 1+ζ
immediately yields
2 =
4rζ 2 (1−r2 )
2ζ 2

dζ
S ′ (w)
(r + ζ)2 (1 − rζ)2
= ′
=−
.
dw
J (ζ)
2r(1 − r2 )(1 + ζ 2 )

6

(18)


2.2

Construction and Verification of the Exact Equilibrium Potential (Part
(a))

We seek a harmonic function Ur on Gr \ {−r} such that:
(i) Ur = 0 on [0, r] and Ur = 2Λ(r) (constant) on ∂D;
(ii) Ur (ζ) = log |w(ζ)| + O(1) = − log |ζ + r| + O(1) as ζ → −r;
(iii) Ur exhibits soft-edge vanishing at w± = e±iψ0 (ζ = ∓i), meaning its complex derivative Fr′ (ζ)
vanishes at ζ = ±i.
Since Ur is constant on ∂D, Schwarz reflection across ∂D (ζ 7→ 1/ζ) extends Fr′ (ζ) dζ to a
meromorphic differential on the elliptic double of Gr (branched at 0, r, r−1 , ∞) with simple poles
at ζ = −r and ζ = −1/r, simple zeros at ζ = ±i, and square-root singularities at 0, r, 1/r. Up to
a real multiplicative constant Cr > 0, this uniquely determines the algebraic differential (5):
Fr′ (ζ) =

Cr (ζ 2 + 1)
p
.
(ζ + r)(1 + rζ) ζ(ζ − r)(1 − rζ)

√
Lemma
2.1
(Boundary
Values,
Residue,
and
Single-Valuedness
of
U
).
With
C
=
r
2 (1 −
r
r
p
√
r2 )/ 1 + r2 and the positive branch of ζ(ζ − r)(1 − rζ) on (r, 1), the real harmonic function
Rζ
Ur (ζ) := Re r Fr′ (s) ds satisfies:
(1) On ζ ∈ (0, r), Fr′ (ζ) is purely imaginary, so Ur = 0 identically on [0, r].
(2) On ζ = Reiθ ∈ ∂D, Fr′ (eiθ ) ieiθ is purely imaginary, so Ur is constant on ∂D and equals
1
2Λ(r) = r Fr′ (s) ds > 0.
(3) As ζ → −r, Resζ=−r Fr′ (ζ) = −1, so Ur (ζ) = − log |ζ + r| + O(1) = log |w(ζ)| + O(1) as
w → ∞, and Ur is single-valued on Gr \ {−r}.
p
Proof. (1) For ζ ∈ (0, r), ζ − r < 0 while ζ > 0 and 1 − rζ > 0, so ζ(ζ − r)(1 − rζ) ∈ iR and
Rζ
hence Fr′ (ζ) ∈ iR. Thus Re r Fr′ (s) ds = 0 on [0, r].
(2) For ζ = eiθ ∈ ∂D, direct algebraic factorization gives
ζ 2 +1 = 2ζ cos θ,
(ζ +r)(1+rζ) = ζ(1+r2 +2r cos θ),
ζ(ζ −r)(1−rζ) = ζ 2 (1+r2 −2r cos θ).
p
Continuing
ζ(ζ − r)(1
it equals 1 − r > 0) yields
p
√− rζ) continuously along ∂D from θ =′ 0 (where
iθ
iθ
2
ζ(ζ − r)(1 − rζ) = ζ 1 + r − 2r cos θ. Substituting into Fr (e ) ie produces
Fr′ (eiθ ) ieiθ =

2iCr cos θ
√
∈ iR
2
(1 + r + 2r cos θ) 1 + r2 − 2r cos θ

(19)

d
for all θ ∈ [−π, π]. Consequently dθ
Ur (eiθ ) = Re(Fr′ (eiθ ) ieiθ ) = 0 identically, so Ur (eiθ ) = Ur (1) =
R1 ′
on all of ∂D.
r Fr (s) ds = 2Λ(r)
p
(3) Continuing ζ(ζ − r)(1 − rζ) from (r, 1) into the upper half-plane to ζ = −r increases both
arg ζ and arg(ζ − r) from 0 to π while 1 − rζ > 0, multiplying
the square root by ei(π+π)/2
= −1.
p
p
2
2
Since ζ(ζ − r)(1 − rζ) ζ=−r = 2r (1 + r ), we have ζ(ζ − r)(1 − rζ) ζ=−r = −r 2(1 + r2 ),
whence
√
Cr (r2 + 1)
Cr 1 + r 2
′
p
= −1.
Resζ=−r Fr (ζ) =
 =− √
r 2(1 − r2 )
(1 − r2 ) −r 2(1 + r2 )

(The cleared-denominator identity is mechanized
in Lean 4 as residue normalization at minus r.)
H ′
Because
the residue at −r is real, Re Fr (ζ) dζ = 0 around any loop enclosing −r; by (1),
H
Re Fr′ (ζ) dζ = 0 around the slit [0, r] as well. Hence Ur is single-valued on Gr \ {−r}, and since
w(ζ) has a simple pole at ζ = −r by (17), Ur (ζ) = − log |ζ + r| + O(1) = log |w(ζ)| + O(1) as
w → ∞.
7


To prove that VR (z) = 12 Ur (ζ(z 2 )) is the actual weighted equilibrium potential of ([−1, 1] ∪
∂D, QR(r) ), we verify the strict variational inequality Ur < 2Λ(r) on the imaginary diameter ζ = it
(t ∈ (−1, 1) \ {0}), the conformal image of ∂D \ Γr .
Lemma 2.2 (Strict Variational Inequality on the Inactive Arc). For every r ∈ (0, 1) and every
d
t ∈ (0, 1), we have dt
Ur (it) > 0. Consequently Ur (±it) < Ur (±i) = 2Λ(r) for all t ∈ (0, 1), i.e.,
(z)

VR (z) < log R(r) strictly everywhere on ∂D \ Γr .
Proof. By conjugation symmetry Ur (ζ) = Ur (ζ), it suffices to treat ζ = it with t ∈ (0, 1). On the
simply connected upper half-disk D+ := {ζ ∈ D : Im ζ > 0}, none of the three linear factors ζ, ζ −r,
or 1 − rζ vanishes, and their arguments vary continuously in arg(ζ) ∈ (0, π), arg(ζ − r) ∈ (0, π),
and arg(1 − rζ) ∈ (−π/2, 0). Defining


p
p

i
:=
ζ(ζ − r)(1 − rζ)
|ζ(ζ − r)(1 − rζ)| exp
arg ζ + arg(ζ − r) + arg(1 − rζ)
2
gives the unique holomorphic branch on D+ extending the positive branch on (r, 1) (where all
three arguments vanish). Evaluating each factor of iFr′ (it) at ζ = it ∈ D+ (t ∈ (0, 1)):
 Since 0 < t < 1, the numerator iCr ((it)2 + 1) = iCr (1 − t2 ) has argument + π2 .
 Let ϕ1 := arctan(t/r) ∈ (0, π/2) and ϕ2 := arctan(rt) ∈ (0, π/2). Then arg(it + r) = ϕ1 and
arg(1 + irt) = ϕ2 .
 Inside the radical, arg(it) = π2 , arg(it − r) = π − ϕ1 , and arg(1 − irt) = −ϕ2 , so

arg

p

it(it − r)(1 − irt) =

 3π ϕ + ϕ
1π
1
2
+ π − ϕ1 − ϕ2 =
−
.
2 2
4
2

Subtracting denominator arguments from + π2 gives


 π
3π ϕ1 + ϕ2
π ϕ1 + ϕ2
′
arg iFr (it) = − (ϕ1 + ϕ2 ) −
−
=− −
.
2
4
2
4
2
Now observe the exact identity (mechanized in Lean 4 as imag axis tangent product lt one):
 
t
tan ϕ1 · tan ϕ2 =
(rt) = t2 < 1
∀t ∈ (0, 1).
r
tan ϕ1 +tan ϕ2
Since ϕ1 , ϕ2 ∈ (0, π/2), tan ϕ1 tan ϕ2 < 1 implies tan(ϕ1 + ϕ2 ) = 1−tan
ϕ1 tan ϕ2 > 0, hence ϕ1 + ϕ2 <
π
π
π
d
′
′
′
′
2 . Therefore arg(iFr (it)) ∈ (− 2 , − 4 ), so dt Ur (it) = Re(iFr (it)) = |Fr (it)| cos(arg(iFr (it))) > 0
strictly for every t ∈ (0, 1). Integrating from t to 1 gives Ur (it) < Ur (i) = 2Λ(r).

By Frostman’s characterization of weighted equilibrium measures [9, Ch. I, Theorem 3.3], once
(z)
1
we verify that µR = 2π
∆VR is a positive probability measure supported on [−1, 1] ∪ Γr (proved
immediately below), Lemma 2.1 and Lemma 2.2 establish Theorem 1.1(a).

2.3

Exact Cancellation of the Equilibrium Density and Total Mass (Parts
(c)–(d))

1. Exact interior Bernstein density on [−1, 1]. Fix x ∈ (0, 1), so w = x2 ∈ (0, 1) maps to
ζ = ζ(x2 ) ∈ (0, r). By symmetry across R, the equilibrium density on [−1, 1] is
dµR
1 ∂VR
1 dUr 2
x
dζ
=
(x + i0+ ) =
(x + i0+ ) · 2x = |Fr′ (ζ)| ·
,
dx
π ∂y
2π dw
π
dw

8


√
R
so β∗ (x; r) := π 1 − x2 dµ
dx satisfies
2

β∗ (x; r)

= x (1 − x ) |Fr′ (ζ)|2
2

2

2
dζ 2
′
2 dζ
= w(1 − w) |Fr (ζ)|
.
dw
dw

(20)

Substituting (17), (18), and (5) into (20) gives
2ζ(1 − r2 )(r − ζ)(1 + rζ)
,
(r + ζ)2 (1 − rζ)2
2r2 (1 − r2 )2 (1 + ζ 2 )2
|Fr′ (ζ)|2 =
,
(1 + r2 )(ζ + r)2 (1 + rζ)2 ζ(r − ζ)(1 − rζ)

w(1 − w) =

(r + ζ)4 (1 − rζ)4
dζ 2
= 2
.
dw
4r (1 − r2 )2 (1 + ζ 2 )2
Multiplying these three rational expressions cancels every factor (1 + ζ 2 )2 , (r − ζ), (r + ζ)4 ,
r2 , ζ, (1 − r2 )2 , and (1 − rζ)3 identically (mechanized in Lean 4 as bernstein density master
cancellation):
1 − r2 1 − rζ
β∗ (x; r)2 =
·
.
1 + r2 1 + rζ
Taking the positive square root yields (8) for all x ∈ (−1, 1), and continuity at x = 0 (ζ(0) = r)
and x = ±1 (ζ(1) = 0) gives
r
1 − r2
1 − r2 p
β∗ (0; r) =
= µ∗ (R),
β∗ (±1; r) =
= µ∗ (R) = θ∗ (R).
2
1+r
1 + r2
Since x2 7→ ζ(x2 ) is strictly decreasing from r to 0 on [0, 1] and ζ 7→ 1−rζ
1+rζ is strictly decreasing on [0, r], β∗ (x; r) is strictly increasing in |x| on [0, 1] and satisfies (10) globally (Lean 4:
bernstein factor upper le one, bernstein factor lower ge mu).
2. Exact outer-minus-inner density on the active arc Γr . Fix w = eiψ ∈ Γr with
−
−iθ on
ψ ∈ (ψ0 , π]. Under (4), S(eiψ ) = iBr cot(ψ/2) maps the inner side |w|
p → 1 to ζ+ = e
the right semicircle (with sin θ = Br cot(ψ/2) ∈ [0, 1) and cos θ = 1 − sin2 θ > 0) and the
outer side |w| → 1+ to ζ− = −eiθ on the left semicircle (where Re ζ− = − cos θ < 0). On the
inner side |w| < 1, Ur < 2Λ(r) near ζ+ (since Ur = 0 on [0, r] and Ur = 2Λ(r) on ∂D), so
∂Ur
dθ
′
∂|w| 1− = +|Fr (ζ+ )| · dψ > 0. On the outer side |w| > 1, Ur > 2Λ(r) near ζ− (since Ur → +∞
∂Ur
dθ
at ζ = −r), so ∂|w|
= +|Fr′ (ζ− )| · dψ
> 0. Therefore the Laplacian jump across |w| = 1 is
1+

1
ρarc (ψ; r) =
2π


∂Ur
∂Ur
−
+
∂|w| 1
∂|w| 1−

Differentiating sin θ = Br cot(ψ/2) gives

dθ
dψ


=

 dθ
1
|Fr′ (ζ− )| − |Fr′ (ζ+ )|
.
2π
dψ

Br
= 2 sin2 (ψ/2)
. From (19), at ζ+ = e−iθ (where
cos θ

Re ζ+ = + cos θ) and ζ− = −eiθ (where Re ζ− = − cos θ) we have respectively
|Fr′ (ζ+ )| =

2Cr cos θ
√
,
2
(1 + r + 2r cos θ) 1 + r2 − 2r cos θ

|Fr′ (ζ− )| =

2Cr cos θ
√
.
(1 + r2 − 2r cos θ) 1 + r2 + 2r cos θ

Taking the difference |Fr′ (ζ− )| − |Fr′ (ζ+ )| cancels cos θ against

dθ
dψ identically and yields (9). Strict
positivity on (ψ0 , π] follows from (1 + r2 + 2r cos θ) − (1 + r2 − 2r cos θ) = 4r cos θ > 0 (Lean 4:

9


outer minus inner sq diff). Evaluating (9) at ψ = π (θ = 0, cos θ = 1, sin(ψ/2) = 1) gives


1
1
−
(1 − r)2 (1 + r) (1 + r)2 (1 − r)
r
α
Cr B r r
r
1
p
=
=
=
1
−
cos
,
(1 − r2 )2
2
2
2(1 + r2 )

Cr B r
π ρarc (π; r) =
2


(Lean 4: arc midpoint density relation). Since VR (z) = log |z| + O(1) as z → ∞ and VR is
(z)
harmonic outside [−1, 1] ∪ Γr , Green’s theorem on |z| = M → ∞ gives total mass µR ([−1, 1] ∪
(z)
Γr ) = 1, completing Theorem 1.1(c).

2.4

Strict Monotonicity and Limiting Behavior of R(r) (Part (b))

Proof of Theorem 1.1(b). We prove strict monotonicity of r 7→ Λ(r) = log R(r) directly from the
Maximum Principle. Fix 0 < r1 < r2 < 1. Then α(r1 ) < α(r2 ), so Γr1 ⊊ Γr2 and Ωr2 ⊊ Ωr1 .
Consider the harmonic difference h(w) := Ur1 (ζr1 (w)) − Ur2 (ζr2 (w)) on the connected domain
b \ ([0, 1] ∪ Γr ).
Ωr2 = C
2
 Since both Ur1 and Ur2 behave as log |w| + O(1) as w → ∞, h has a removable singularity at
∞ and is harmonic on all of Ωr2 .
 On [0, 1], h = 0.
 Suppose for contradiction that Λ(r1 ) ≤ Λ(r2 ). Then h = 2Λ(r1 ) − 2Λ(r2 ) ≤ 0 on Γr1 ,
while on the nonempty set Γr2 \ Γr1 (which lies in the inactive arc of r1 ), Lemma 2.2 gives
Ur1 < 2Λ(r1 ) ≤ 2Λ(r2 ) = Ur2 , so h < 0 strictly.
 By the Strong Maximum Principle on Ωr , h(w) < 0 throughout Ωr , so its pullback e
h(z) :=
2

2

(z)

h(z 2 ) = 2(VR(r1 ) (z) − VR(r2 ) (z)) is strictly negative everywhere on C \ ([−1, 1] ∪ Γr2 ). Yet
z = 0 is a smooth interior point of (−1, 1) (strictly bounded away from the endpoints ±1 and
(z)
Γr2 ), where e
h(0) = 0 and the upward normal derivative is

dµR(r1 )
dµR(r2 )
(0) −
(0)
dx
dx


1 − r12 1 − r22
= 2 β∗ (0; r1 ) − β∗ (0; r2 ) = 2
−
>0
1 + r12 1 + r22

∂e
h
(0 + i0+ ) = 2π
∂y


2

1−r
(since r 7→ 1+r
2 is strictly decreasing on (0, 1), Lean 4: mu strictly decreasing). This forces
e
h(iy) > 0 for small y > 0, a contradiction.

Hence Λ(r1 ) > Λ(r2 ) strictly for all 0 < r1 < r2 < 1. Real-analyticity on (0, 1) is immediate
after the rational desingularization ζ = r + (1 − r)s2 (s ∈ [0, 1]), which removes the square-root
singularity at ζ = r:
r
Z
(ζ(s)2 + 1) ds
2(1 − r) 1
2
p
Λ(r) = r(1 − r )
,
ζ(s) = r + (1 − r)s2 .
1 + r2 0 (ζ(s) + r)(1 + rζ(s)) ζ(s)(1 − rζ(s))
(21)
We now evaluate both limits in (7):
 Limit r → 0+ . Substituting ζ = ru (u ∈ [1, 1/r]) into (6) gives

1 − r2

Λ(r) = p
2(1 + r2 )

Z 1/r
1

(1 + r2 u2 ) du
p
.
(u + 1)(1 + r2 u) u(u − 1)(1 − r2 u)

10


R 1/r
√
Splitting at u = 1/(2r) (where the tail satisfies 1/(2r) ≤ C r → 0) and applying dominated
convergence on [1, 1/(2r)] yields
Z ∞
du
1
p
lim Λ(r) = √
.
+
r→0
2 1 (u + 1) u(u − 1)
Setting u = 1 + t2 (t ∈ (0, ∞)) and then t = tan φ (φ ∈ (0, π/2)) evaluates this elementary
integral in closed form:
Z ∞
Z π/2 √
2 dt
1
2 cos φ
√
√
=
dφ
2 − sin2 φ
2 0 (t2 + 2) t2 + 1
0


√
sin φ π/2
1
= log(1 + 2).
= arctanh √
= arctanh √
2
2
0
√
Hence limr→0+ R(r) = 1 + 2.
 Limit r → 1− and near-1 law. Setting r = 1 − ε (ε → 0+ ) and ζ = 1 − εv (v ∈ [0, 1],
dζ = −ε dv) in (6), we have ζ − r = ε(1 − v), 1 − rζ = ε(1 + v − εv) = p
ε(1 + v)(1 + O(ε)),
2
ζp
+1 = 2+O(ε), (ζ+r)(1+rζ) =√4+O(ε), and Cr = 2ε(1+O(ε)). Because (ζ − r)(1 − rζ) =
ε (1 − v)(1 + v)(1 + O(ε)) = ε 1 − v 2 (1 + O(ε)), dominated convergence on v ∈ [0, 1] yields

Cr 2
·
Λ(1 − ε) =
2 4

Z 1
0

ε dv

ε
p
+ O(ε ) =
2
ε (1 − v)(1 + v)
2

Z 1

√

0

dv
π
+ O(ε2 ) = ε + O(ε2 ).
2
4
1−v

2

Meanwhile µ∗ (R(1 − ε)) = 1−(1−ε)
= ε + O(ε2 ) (Lean 4: near one mu identity). Dividing
1+(1−ε)2
∗ (R)
4
yields limr→1− R(r) = 1 and limR→1+ µlog
R = π.

This completes the proof of Theorem 1.1.

3

Sharp Upper Bounds via Two-Step Blaschke–Rouché ZeroCounting

We now prove the sharp upper bounds in Theorem 1.2, together with the local-cosine
oscillation
√
property needed for Theorem 1.3. Throughout this section, fix R ∈ (1, 1 + 2), C ≥ 1, and let
r = r∗ (R), VR , and µR be given by Theorem 1.1.

3.1

Subharmonic Majorization and Riesz Representation in the Joukowsky
Plane

Lemma 3.1 (Global Subharmonic Majorization). Every polynomial p ∈ Pd (R, C) satisfies
|p(z)| ≤ C edVR (z)

for all z ∈ C.

(22)

b \ ([−1, 1] ∪ Γ(z)
Proof. Define u(z) := d1 log |p(z)| − VR (z) − d1 log C on the open domain Dr := C
r ).
1
On Dr \ {∞}, VR is harmonic and d log |p| is subharmonic, so u is subharmonic. As z → ∞,
1
d log |p(z)| ≤ log |z| + O(1) and VR (z) = log |z| + O(1), so u is bounded above near ∞ and extends
(z)

subharmonically across ∞. On the boundary ∂Dr = [−1, 1] ∪ Γr , we have u ≤ 0 on [−1, 1] (where
(z)
|p| ≤ 1 ≤ C and VR = 0) and u ≤ 0 on Γr ⊂ ∂D (where |p| ≤ CRd and VR = log R). By the
Maximum Principle for subharmonic functions on Dr , u(z) ≤ 0 for all z ∈ Dr , yielding (22).
Pull back VR to the exterior Joukowsky plane {|w| > 1} via z(w) = 12 (w + w−1 ). Because
(z)

(z)

(z)

ϕ0 = π2 − α2R > 0, the active arcs Γr = Γ+ ∪ Γ− lie at strictly positive distance from [−1, 1]
11


eR = Γ
e+ ∪ Γ
e − ⊂ {|w| > 1} consist of two
and from each other; hence their Joukowsky preimages Γ
R
R
disjoint smooth compact arcs at distance d0 (R) > 0 from |w| = 1. Let µ
eR be the pullback of
e
e
µR |Γ(z) onto ΓR (total mass marc = µ
eR (ΓR ) ∈ (0, 1)), and let g(w, u) := log 1−uw
w−u be the Green
r
function of {|w| > 1} with pole at u ∈ {|u| > 1}.
Lemma 3.2 (Riesz Representation on {|w| > 1}). For every w ∈ C with |w| > 1,
Z

VR z(w) = log |w| −
g(w, u) de
µR (u).

(23)

eR
Γ

Moreover, the inward radial derivative at w = eiθ satisfies
Z
|u|2 − 1
de
µR (u)
∀θ ∈ [0, 2π].
(24)
β∗ (cos θ; R) = 1 −
e R |eiθ − u|2
Γ
R
µR (u) on {|w| > 1}. Both VR (z(w)) and
Proof. Set h(w) := VR (z(w)) − log |w| + ΓeR g(w, u) de
R
− ΓeR g(w, u) de
µR (u) share the distributional Laplacian 2πe
µR on {|w| > 1}, so h is harmonic
on {|w| > 1}. Since VR (z(w)) − log |w| and g(w, u) remain bounded as w → ∞, h extends
harmonically across ∞. On |w| = 1, VR (z(w)) = log |w| = g(w, u) = 0, so h extends continuously
to 0 on |w| = 1. By the Maximum Principle on {|w| > 1} ∪ {∞}, h ≡ 0, establishing (23).
R
2 −1
∂
Differentiating (23) radially at |w| = 1+ gives ∂ρ
VR (z(ρeiθ )) ρ=1+ = 1 − ΓeR |e|u|
µR (u). Since
iθ −u|2 de
R
z(ρeiθ ) = cos θ + i(ρ − 1) sin θ + O((ρ − 1)2 ) as ρ → 1+ , the left-hand side equals sin θ ∂V
∂y (cos θ +
R
i0+ ) = π sin θ dµ
dx (cos θ) = β∗ (cos θ; R), proving (24).

3.2

Discretized Blaschke Product and Master Rouché Zero-Counting Lemma


e+ , Γ
e− ) .
Fix ε ∈ (0, 1/4) and choose a smooth neighborhood radius 0 < δ < 41 min d0 (R), dist(Γ
R
R
e R ) < δ} ⊂ {|w| > 1}, the disjoint union of two smooth simplySet Nδ := {w ∈ C : dist(w, Γ
e + and Γ
e − with compact smooth boundary ∂Nδ . Since g(w, u) > 0
connected domains surrounding Γ
R
R
e R , we have
is C ∞ on ∂Nδ × Γ
cδ :=

min

g(w, u) > 0.

eR
(w,u)∈∂Nδ ×Γ

e + into S
For each integer d ≥ 1, set S := ⌊(1 − ε) m4arc d⌋. Partition the first-quadrant half-arc of Γ
R
marc
subarcs of equal µ
eR -mass 4S , let u1 , . . . , uS be their equal-mass midpoints, and form the 4-fold
S
e
symmetric set of 4S distinct points {uj }4S
j=1 := {uk , −uk , uk , −uk }k=1 ⊂ ΓR . Define
D+ (w) :=

4S
Y

(w − uj ),

j=1

D− (w) :=

4S
Y

(1 − uj w),

j=1

Bd (w) := wd

D+ (w)
.
D− (w)

(25)

Because {uj } is 4-fold symmetric and conjugation-invariant, D+ and D− have real coefficients,
|Bd (eiθ )| = 1 for all θ ∈ R (Lean 4: blaschke factor unit circle eq), Bd (1) = +1, and
Bd (w−1 ) = Bd (w)−1 identically. Writing Bd (eiθ ) = eiΦd (θ) with Φd (0) = 0, logarithmic differentiation gives the phase velocity
4S
X
|uj |2 − 1
′
Φd (θ) = d −
.
(26)
|eiθ − uj |2
j=1

Because ρarc (ψ; r) > 0 is strictly positive and continuous on the open arc (ψ0 , π], the cumulative
distribution function of µ
eR along each quadrant half-arc is strictly increasing and continuous, so its
inverse quantile function is uniformly continuous on [0, 1]; hence the maximum arclength of the 4S
equal-mass subarcs tends to 0 as S → ∞. Consequently, for any family of equicontinuous
P4S functions
arc
{K(w, ·)}w∈X on a compact parameter set X, the equal-mass Riemann sums m4S
j=1 K(w, uj )
12


converge to

R

µR (u) uniformly for w ∈ X.
e R K(w, u) de
Γ

Applying this to the C ∞ Poisson kernel

2 −1
e
u 7→ |e|u|
iθ −u|2 on [0, 2π] × ΓR and using (24) yields


Φ′d (θ)
= 1 − (1 − ε) 1 − β∗ (cos θ; R) + o(1) = β∗ (cos θ; R) + ε 1 − β∗ (cos θ; R) + o(1) (27)
d
uniformly for θ ∈ [0, 2π] as d → ∞. Since β∗ (cos θ; R) ≥ µ∗ (R) > 0, there exists d1 = d1 (R, ε) such
that Φ′d (θ) > 0 strictly for all θ ∈ [0, 2π] and all d ≥ d1 , with total winding Φd (2π) = 2π(d − 4S).
√
Lemma 3.3 (Master Blaschke–Rouché Zero-Counting Lemma). Let R ∈ (1, 1 + 2), C0 ≥ 1,
ε ∈ (0, 1/4), and δ be as above. There exists d0 = d0 (R, C0 , ε,
Pδ) such that for every d ≥ d0 , every
λ ≥ 1, every ψ ∈ R, and every Laurent polynomial F (w) = dn=−d an wn satisfying
F (eiθ ) ∈ R

(∀θ ∈ R),

|F (w)| ≤ C0 edVR (z(w))

(∀w ∈ ∂Nδ ),

(28)

the trigonometric difference

∆λ,ψ (θ) := λ cos Φd (θ) + ψ − F (eiθ )

(29)

either vanishes identically or has at most 2(d − 4S) zeros (counted with multiplicity) on [0, 2π).

Proof. Assume ∆λ,ψ ̸≡ 0. Set Qλ,ψ (w) := λ2 eiψ Bd (w) + e−iψ Bd (w)−1 and clear denominators to
form the nonzero polynomial

H(w) := wd D+ (w)D− (w) Qλ,ψ (w) − F (w)
λ
λ
= eiψ w2d D+ (w)2 + e−iψ D− (w)2 − wd D+ (w)D− (w)F (w).
2
2
Since deg(D+ ) = deg(D− ) = 4S and wd F (w) has degree at most 2d, we have deg(H) ≤ 2d +
8S. Moreover, because Qλ,ψ and F are both real-valued on |w| = 1, Schwarz reflection gives
Qλ,ψ (1/w) = Qλ,ψ (w) and F (1/w) = F (w) on C \ {0}. Directly from (25), w4S D+ (1/w) =
Q4S
Q4S
4S
j=1 (1 − uj w) = D− (w) and w D− (1/w) =
j=1 (w − uj ) = D+ (w) (using that 4S is even and
{uj } is conjugation-invariant). Combining these gives the exact conjugate-palindromic symmetry


w2d+8S H(1/w) = wd w4S D+ (1/w) w4S D− (1/w) Qλ,ψ (1/w) − F (1/w) = H(w).
Consequently, every zero w∗ ∈ Nδ ⊂ {|w| > 1} of H pairs with a distinct reflected zero 1/w∗ ∈
Nδ−1 ⊂ {|w| < 1} of identical multiplicity.
eR ,
On ∂Nδ , since (w, u) 7→
g(w, u) is equicontinuous (indeed C ∞ ) on the compact set ∂Nδ × Γ
1 P4S
weak-∗ convergence of 4S j=1 δuj to µ
eR /marc and (23) yield
Z
4S
1
1X
log |Bd (w)| = log |w| −
g(w, uj ) = log |w| − (1 − ε)
g(w, u) de
µR (u) + oδ (1)
d
d
eR
Γ
j=1
Z


= VR z(w) + ε
g(w, u) de
µR (u) + oδ (1) ≥ VR z(w) + εmarc cδ + oδ (1)
eR
Γ

uniformly for w ∈ ∂Nδ as d → ∞. Since VR (z(w)) > 0 on ∂Nδ and λ ≥ 1, for all d ≥ d0 (R, C0 , ε, δ)
we have |Bd (w)| ≥ 4C0 edVR (z(w)) ≥ 4 on ∂Nδ , whence
λ
λ
λ iψ
e Bd (w) > e−iψ Bd (w)−1 + C0 edVR (z(w)) ≥ e−iψ Bd (w)−1 − F (w)
2
2
2
strictly on all of ∂Nδ . Multiplying by |wd D+ (w)D− (w)| > 0 on ∂Nδ , Rouché’s theorem implies
that H(w) has the same number of zeros inside Nδ as λ2 eiψ w2d D+ (w)2 , namely 8S zeros counted
with multiplicity. By the conjugate-palindromic symmetry above, H(w) also has 8S zeros inside
Nδ−1 ⊂ {|w| < 1}. Since Nδ , Nδ−1 , and |w| = 1 are pairwise disjoint, the number of zeros of H(w)
on |w| = 1 — and hence of ∆λ,ψ (θ) on [0, 2π) — is at most
(2d + 8S) − 8S − 8S = 2(d − 4S),
matching Lean 4 rouche unit circle zero cap.
13


3.3

Two-Step Proof of the Sharp Bernstein, Local-Cosine, and Markov Upper
Bounds

Proposition√3.4 (Sharp Interior Bernstein, Local-Cosine, and Markov Upper Bounds). Fix
R ∈ (1, 1 + 2), C ≥ 1, and ε ∈ (0, 1/4). There exists d0 = d0 (R, C, ε) such that every
p ∈ Pd (R, C) with d ≥ d0 satisfies:
(a) Szegő–Bernstein inequality: for every θ ∈ (0, π) (setting x = cos θ),

1 − x2 p′ (x)2 + Φ′d (θ)2 p(x)2 ≤ Φ′d (θ)2 ;
in particular,

√

(30)


1 − x2 |p′ (x)| ≤ Φ′d (θ) = β∗ (x; R) + ε(1 − β∗ (x; R)) + o(1) d.

(b) Local-cosine comparison: if p(cos θ0 ) = cos ϕ0 with θ0 ∈ [0, π] and ϕ0 ∈ [0, π], then setting
Deff := maxθ Φ′d (θ) = (θ∗ (R) + O(ε)) d, we have


π − ϕ0
∩ [0, π − θ0 ],
(31)
p cos(θ0 + t) ≥ cos(ϕ0 + Deff t) ∀t ∈ 0,
Deff
and symmetrically p(cos(θ0 − t)) ≥ cos(ϕ0 + Deff t) on the left.
(c) Sharp Markov inequality (for all p, regardless of |p(±1)|):

|p′ (±1)| ≤ ∥p′ ∥[−1,1] ≤ µ∗ (R) + O(ε) d2 .

(32)

Proof. Set m := d − 4S. For any p ∈ Pd (R, C), P (w) := p( 12 (w + w−1 )) satisfies (28) with C0 = C
by Lemma 3.1. Since Φd increases strictly by 2πm on [0, 2π), for every λ > 1 and every ψ ∈ R
there are 2m nodes 0 ≤ τ0 < τ1 < · · · < τ2m−1 < 2π where Φd (τk ) + ψ ≡ kπ (mod 2π), at which
∆λ,ψ (τk ) = (−1)k λ − P (eiτk ) strictly alternates sign. By the Intermediate Value Theorem, ∆λ,ψ
has at least 2m zeros on [0, 2π), one in each open arc (τk , τk+1 ). By Lemma 3.3, ∆λ,ψ has at
most 2m zeros counted with multiplicity; hence all 2m zeros are simple and no additional zero or
tangential zero can occur.
Proof of (a) and (b). Fix θ0 ∈ (0, π) and λ > 1. Since |p(cos θ0 )| ≤ 1 < λ, there are two choices
ofp
ψ ∈ [0, 2π) with λ cos(Φd (θ0 ) + ψ) = p(cos θ0 ), having opposite signs of sin(Φd (θ0 ) + ψ) =
± 1 − p(cos θ0 )2 /λ2 . Pick the choice for which −λΦ′d (θ0 ) sin(Φd (θ0 ) + ψ) has the same sign as
d
d
dθ p(cos θ) θ0 (if dθ p(cos θ) θ0 = 0, (30) holds trivially). Denote the enclosing sign-change interval
of ∆λ,ψ containing θ0 by (τk , τk+1 ), where ∆λ,ψ (τk ) = (−1)k λ − p(cos τk ) has sign (−1)k and
∆λ,ψ (τk+1 ) has sign (−1)k+1 . Note that the sign of −λΦ′d (θ0 ) sin(Φd (θ0 ) + ψ) is (−1)k+1 (the
d
direction of decrease/increase of λ cos(Φd (θ) + ψ) from (−1)k λ to (−1)k+1 λ). If dθ
p(cos θ) θ0 =
p
Φ′d (θ0 ) λ2 − p(cos θ0 )2 , then ∆λ,ψ (θ0 ) = ∆′λ,ψ (θ0 ) = 0, giving a zero of multiplicity ≥ 2 at θ0 in
addition to at least onep
zero in each of the other 2m − 1 open arcs, contradicting the 2m cap. If
d
′ (θ ) λ2 − p(cos θ )2 , then ∆′ (θ ) = −λΦ′ (θ ) sin(Φ (θ )+ψ)− d p(cos θ)
p(cos
θ)
>
Φ
0
d 0
d 0
λ,ψ 0
d 0
dθ
dθ
θ0
θ0
has sign (−1)k (matching ∆λ,ψ (τk ) and opposite to ∆λ,ψ (τk+1 )). Hence for small η > 0, ∆λ,ψ (θ0 −η)
has sign (−1)k+1 while ∆λ,ψ (θ0 + η) has sign (−1)k , forcing by the Intermediate Value Theorem an
extra zero in (τk , θ0 ) and an extra zero in (θ0 , τk+1 ) — three distinct zeros in (τk , τp
k+1 ) and at least
d
′
2m + 2 zeros on [0, 2π), contradicting Lemma 3.3. Thus dθ p(cos θ0 ) < Φd (θ0 ) λ2 − p(cos θ0 )2
d
for every λ > 1. Letting λ ↓ 1 gives (30). Equivalently, dθ
arccos(p(cos θ)) ≤ Φ′d (θ) ≤ Deff
whenever |p(cos θ)| < 1; integrating from θ0 to θ0 ± t yields (31).
Proof of (c) (Step 2: Sine Blaschke–Rouché on the odd derivative transform). By (30)
and (27), for all d ≥ d1 (R, C, ε) we have uniformly on [−1, 1]:
p

max
1 − x2 |p′ (x)| ≤ max Φ′d (θ) ≤ θ∗ (R) + 2ε d =: Md .
(33)
x∈[−1,1]

θ

14


Next we bound |p′ (z)| on D via Cauchy’s integral formula on circles |ζ − z| = 1/d. Multiplying (5)
and (18) cancels the factor (1 + ζ 2 ) identically:
Fr′ (ζ)

dζ
Cr (r + ζ)(1 − rζ)2
p
,
=−
dw
2r(1 − r2 )(1 + rζ) ζ(ζ − r)(1 − rζ)

which remains uniformly bounded on D \ (Bη (0) ∪ Bη (r) ∪ Bη (−r)) for every η > 0 — in particular
right across the soft edges ζ = ∓i (w± = e±iψ0 ). Pulling back via VR (z) = 12 Ur (ζ(z 2 )), it follows
that |∇VR (z)| ≤ L1 (R) < ∞ uniformly on a compact neighborhood of ∂D \ {|z ∓ 1| < ρ0 (R)} (for a
small fixed ρ0 (R) > 0), while on {|z ∓ 1| ≤ ρ0 (R)} continuity of VR and VR (±1) = 0 < log R ensure
VR (ζ) ≤ 12 log R < log R once ρ0 (R) is chosen small enough. Therefore VR (ζ) ≤ log R+L1 (R)/d for
all |ζ| ≤ 1 + 1/d and all sufficiently large d. By Lemma 3.1, |p(ζ)| ≤ CeL1 (R) Rd on {|ζ| ≤ 1 + 1/d},
so Cauchy’s integral formula yields
|p′ (z)| ≤ d

max

|ζ|≤1+1/d

|p(ζ)| ≤ CeL1 (R) d Rd

∀z ∈ D.

Define the normalized odd Laurent polynomial of degree at most d:


w − w−1 ′ w + w−1
e
:=
G(w)
p
.
2iMd
2
e iθ ) = sin θ p′ (cos θ) is real and odd on |w| = 1, satisfies |G(e
e iθ )| ≤ 1 everywhere on |w| = 1
Then G(e
Md
√
√
−1
by (33), and on {|z(w)| ≤ 1} (where | w−w
| = | z 2 − 1| ≤ 2) satisfies
2i
√

2 CeL1 (R) d Rd
e
|G(w)|
≤
≤
(θ∗ (R) + 2ε) d

√

2 CeL1 (R) d
R =: C ′ Rd ,
θ∗ (R)

with C ′ = C ′ (R, C) independent of d. By the same subharmonic Maximum Principle proof as
e
Lemma 3.1, |G(w)|
≤ C ′ edVR (z(w)) everywhere on {|w| ≥ 1}.
e
Thus G satisfies (28) with C0 = C ′ . Applying Lemma 3.3 with ψ = − π2 and any λ > 1 shows
e iθ ) has at most 2m zeros on [0, 2π). Yet ∆λ,−π/2 vanishes at
that ∆λ,−π/2 (θ) = λ sin Φd (θ) − G(e
∗ in (0, π) where Φ (θ ∗ ) = (k − 1 )π it strictly
θ = 0 and θ = π, and at the m points θ1∗ < · · · < θm
d k
2
alternates sign, forcing m − 1 zeros on (0, π) and m − 1 zeros on (π, 2π), totaling 2 + 2(m − 1) = 2m
e ′ (0) > λΦ′ (0), then ∆λ,−π/2 (θ) < 0 for small θ > 0 while ∆λ,−π/2 (θ∗ ) > 0, producing
zeros. If G
1
d
an extra zero in (0, θ1∗ ) and by odd symmetry another in (−θ1∗ , 0), for at least 2m + 2 zeros — a
e by −G
e and repeating at θ = π gives |G
e ′ (0)|, |G
e ′ (π)| ≤ Φ′ (0) as λ ↓ 1.
contradiction. Replacing G
d
e (which satisfies Lemma 3.3 for every ψ ∈ R),
More generally, by the proof of part (a) applied to G
d e iθ
we have | dθ
G(e )| ≤ Φ′d (θ) ≤ maxη Φ′d (η) ≤ Md for all θ ∈ [0, π]. Therefore:
e ′ (0)| ≤ Md Φ′ (0) ≤ M 2 = (µ∗ (R) + O(ε)) d2 .
 At the endpoints: |p′ (±1)| = Md |G
d
d
 At any x0 = cos θ0 ∈ (−1, 1) with sin θ0 ≥ 1/Md : (33) gives |p′ (x0 )| ≤ Md / sin θ0 ≤ Md2 .
 At any x0 = cos θ0 ∈ (−1, 1) with 0 < sin θ0 < 1/Md (assuming θ0 < π/2; the case π − θ0 is
e
e iθ0 )| ≤ θ0 maxξ | d G(e
e iξ )| ≤
symmetric): since G(1)
= 0, the Mean Value Theorem gives |G(e
dξ
iθ0

)|
2 θ0
2
−2
θ0 Md , whence |p′ (cos θ0 )| = Md |G(e
sin θ0 ≤ Md sin θ0 = Md (1 + O(d )).
e

Hence ∥p′ ∥[−1,1] ≤ (µ∗ (R) + O(ε)) d2 uniformly across [−1, 1].
Letting ε ↓ 0 in Proposition 3.4(a) and (c) proves both sharp upper bounds in Theorem 1.2.

15


4

Sharp Matching Lower Bounds via Chebyshev–Faber Truncation

We now construct explicit degree-d real polynomials in Pd (R, 1) matching both upper bounds in
Theorem 1.2 to the exact constant.
√
Proof of Matching Lower Bounds in Theorem 1.2. Fix R ∈ (1, 1 + 2) and any R′ ∈ (1, R). Let
e R′ , and µ
r′ = r∗ (R′ ), VR′ , Γ
eR′ be the equilibrium objects of Theorem 1.1 at radius R′ . For each
′
e
integer d ≥ 2, set S := ⌊ marc4(R ) d⌋ (full arc mass, ε = 0) and let {uj }4S
j=1 ⊂ ΓR′ be the 4-fold
symmetric equal-mass quantile points of µ
eR′ . Form the Blaschke product
Bd (w) := wd

4S
Y
w − uj
j=1

1 − uj w

,

Bd (eiθ ) = eiΦd (θ) ,

which is holomorphic on {|w| > ρ0 } where ρ0 := maxu∈Γe ′ |u|−1 < 1, has real Laurent coefficients
R

(by conjugation symmetry), and satisfies Bd (w) = O(wd ) as w → ∞. Its Laurent expansion on
{|w| > ρ0 } therefore terminates above degree d:
Bd (w) =

d
X

cn wn ,

cn ∈ R.

(34)

n=−∞

Define the exact degree-d real Chebyshev–Faber truncation polynomial
pd (z) := c0 +

d
X

cn Tn (z),

iθ

pd (cos θ) = Re Bd (e ) −

n=1

∞
X

c−n cos(nθ).

(35)

n=1

For the interior Bernstein lower bound at any fixed x0 = cos θ0 ∈ (−1, 1), we tune the phase at θ0
while preserving real coefficients, holomorphicity on {|w| > max(ρ0 , 1/2)}, and growth O(wd ) at
∞ by multiplying Bd (w) by an inverted interior-pole Blaschke factor


1 − aw
1 1
:=
ψa (w)
,
a∈ − ,
.
w−a
2 2
Indeed, ψa has its sole pole at w = a ∈ [−1/2, 1/2] ⊂ D, satisfies ψa (w) = −a + O(w−1 ) = O(1)
as w → ∞ (so the degree at ∞ remains d), and satisfies |ψa (eiθ )| = 1 for all θ ∈ R. On |w| = 1,

a sin θ0
1−aeiθ0
ψa (eiθ0 ) = e−iθ0 1−ae
−iθ0 has phase −θ0 − 2 arctan 1−a cos θ0 , which as a varies over [−1/2, 1/2]
sweeps continuously over an interval of strictly positive length


sin θ0
sin θ0
2 arctan
+ 2 arctan
> 0.
2 − cos θ0
2 + cos θ0
Choosing a fixed integer k = k(x0 ) ≥ 1 independent of d so that k times this sweep length exceeds
π, we set Bd,a (w) := ψa (w)k Bd (w) (with unit-circle phase Φd,a (θ)). Then Bd,a is holomorphic
on {|w| > max(ρ0 , 1/2)}, satisfies Bd,a (w) = O(wd ) at ∞ (so its Laurent expansion terminates
above degree d), has real coefficients, and for every large d admits ad ∈ [−1/2, 1/2] such that
d
sin Φd,ad (θ0 ) = ±1, i.e., dθ
Re Bd,ad (eiθ ) θ0 = Φ′d,ad (θ0 ), while Φ′d,ad (θ) = Φ′d (θ) + Ok (1) =

d β∗ (cos θ; R′ ) + o(1) . Let pd,ad (z) be the corresponding degree-d Chebyshev–Faber truncation
of Bd,ad .
We verify the three asymptotic properties of pd (and identically of pd,ad ):
Step 1: Exponential decay of the negative Laurent tail. Fix ρ ∈ (max(ρ0 , 3/4), 1)
e R′ . Since
close enough to 1 that the inverted circle |w|
e = ρ−1 lies strictly inside {|w| > 1} \ Γ
VR′ (z(w))
e > 0 strictly everywhere on {|w|
e > 1}, we have mρ := min|w|=ρ
e > 0. For
−1 VR′ (z(w))
e
16


every w on |w| = ρ, setting w
e = 1/w (|w|
e = ρ−1 ) gives by conjugation symmetry and uniform
weak-∗ convergence of the smooth Green potential on |w|
e = ρ−1 :


4S


X
1
|Bd (w)| = |Bd (w)|
e −1 = exp−d log |w|
e −
g(w,
e uj ) 
d
j=1


= exp −d VR′ (z(w))
e + oρ (1) ≤ Cρ e−dmρ /2
for all sufficiently large d. (For Bd,ad , on |w| = ρ > 3/4 with |ad | ≤ 1/2 we have |w − ad | ≥ 1/4
and |1 − ad w| ≤ 3/2, so |ψad (w)|k ≤ 6k = Ok (1).) By Cauchy’s integral formula on |w| = ρ,
1
|c−n | =
2πi

I

Bd (w) wn−1 dw ≤ Cρ ρn e−dmρ /2

∀n ≥ 1.

(36)

Cρ ρ(1 + ρ) −dmρ /2
e
.
(1 − ρ)3

(37)

|w|=ρ

Summing (36) over n ≥ 1 immediately gives
∞
X
n=1

|c−n | ≤

Cρ ρ −dmρ /2
e
,
1−ρ

∞
X
n=1

n2 |c−n | ≤

P
Step 2: Norm on [−1, 1] and derivatives. Since pd (cos θ) = Re Bd (eiθ ) − ∞
n=1 c−n cos(nθ)
and | Re Bd (eiθ )| ≤ 1, (37) gives ∥pd ∥[−1,1] = 1 + O(e−dmρ /2 ). At x = 1 (θ = 0), differentiating
d
Re Bd (eiθ ) = cos Φd (θ) twice at θ = 0 gives dx
Re Bd (ei arccos x ) x=1 = Φ′d (0)2 , so (37) and (27)
(with ε = 0) yield

2

p′d (1) = Φ′d (0)2 + O e−dmρ /2 = θ∗ (R′ ) + o(1) d2 = µ∗ (R′ ) + o(1) d2 .
Similarly, at any fixed x0 = cos θ0 ∈ (−1, 1), the real polynomial pd,ad satisfies ∥pd,ad ∥[−1,1] =
1 + O(e−dmρ /2 ) and
q


1 − x20 |p′d,ad (x0 )| = Φ′d,ad (θ0 ) + O e−dmρ /2 = β∗ (x0 ; R′ ) + o(1) d.
Step 3: Unit-disk norm bound ∥pd ∥D ≤ Rd . For every z ∈ D \ [−1, 1] with Joukowsky image
√
P
w = z + z 2 − 1 (|w| > 1), substituting Tn (z) = 12 (wn + w−n ) into pd (z) = c0 + dn=1 cn Tn (z)
yields
∞
d
 1

X
X
1
pd (z) =
Bd (w) −
c−n w−n +
c0 +
cn w−n .
(38)
2
2
n=1
n=1
P
The second term Q− (w) := c0 + dn=1 cn w−nPis holomorphic on {|w| > 1}∪{∞} and continuous on
−n | ≤ 1 + O(e−dmρ /2 ), so by the Maximum
{|w| ≥ 1}; on |w| = 1, |Q− (w)| = |Bd (w) − ∞
n=1 c−n w
Modulus Principle |Q− (w)| ≤ 1 + O(e−dmρ /2 ) everywhere on {|w| ≥ 1}.
To bound |Bd (w)| on KD := {w ∈ C : |w| > 1, |z(w)| ≤ 1}, choose δ > 0 small enough that
e R′ ). On the compact set KD \ Nδ (at distance ≥ δ from
VR′ (z(w)) ≤ log R′ + 13 log(R/R′ ) on Nδ (Γ
e
ΓR′ ), uniform weak-∗ convergence of the smooth Green potential and VR′ (z(w)) ≤ log R′ on KD
give
1
log |Bd (w)| = VR′ (z(w)) + oδ (1) ≤ log R′ + oδ (1)
∀w ∈ KD \ Nδ .
d
On the other hand, Bd (w) is holomorphic inside Nδ (all its poles 1/uj lie inside |w| < 1), so by
the Maximum Modulus Principle on Nδ ,
 

1
R
max |Bd (w)| = max |Bd (w)| ≤ exp d log R′ + log ′ + oδ (1) .
w∈∂Nδ
3
R
w∈Nδ
17


Substituting both bounds and (37) into (38) gives, for all sufficiently large d,

 
1
1
2
R
′
+ 1 ≤ Rd .
max |pd (z)| ≤ exp d log R + log ′
2
3
R
2
z∈D
(For pd,ad , for every |w| ≥ 1 and |ad | ≤ 1/2 we have |ψad (w)| =

1−ad w
w−ad

≤ 1+|w|/2
|w|−1/2 ≤ 3, since 3(|w|−

1/2) − (1 + |w|/2) = 52 (|w| − 1) ≥ 0; thus |Bd,ad (w)| ≤ 3k |Bd (w)| everywhere on |w| ≥ 1, and the
Ok (1) constant 3k is absorbed by the exponential slack (R/R′ )d/3 , keeping |pd,ad (z)| ≤ 12 Rd for all
large d.) Renormalizing pbd := pd /∥pd ∥[−1,1] and pbd,ad := pd,ad /∥pd,ad ∥[−1,1] yields degree-d polynop
p′d,ad (x0 )|/d ≥
mials in Pd (R, 1) achieving lim inf d→∞ pb′d (1)/d2 ≥ µ∗ (R′ ) and lim inf d→∞ 1 − x20 |b
β∗ (x0 ; R′ ). Letting R′ ↑ R by continuity of µ∗ and β∗ completes the proof of Theorem 1.2.
(b) Boolean Block-Sensitivity Bounds & Unit-Disk Limit

(a) Feasible Chebyshev–Faber Lower Bounds (‖ ‖ⅅ < 2 )
d

pd

Wellens (2022)
classical Markov

0.82

′

d

p

0.81650

Univariate sharp
(ARR-2026-29QE)

0.80

d

pd

−

Normalized derivative (1)/( 2 ‖ ‖[ 1, 1] )

0.84

0.78
Laurent tail ‖

pd −

0.76

10 2

Re  ‖[ 1, 1]
d

0.61149

Univariate barrier
9/16 (2-root Cheb.)

−

−

0.56250

10 4
−

0.74

10 6

6-pole Blaschke
(ARR-2026-0N9P)

−

10 8

0.72

−

0.54362

10 10
−

0.70

= 1.995 (‖ ‖ⅅ < 2 )
= 1.900 (μ * (1.9) = 0.7793)
Sharp limit μ * (2) = 0.83312
R

R

0.68

′

pd

′

100

200

d

10 12
−

10

20

300
400
500
Polynomial degree

Degree

30

40

600

700

d

This paper (Thm. 3)
Exact * μ * (2)

0.50944

Unit-disk barrier 0.5000 < * μ * (2)

c

c

0.5
0.6
0.7
0.8
Asymptotic block-sensitivity coefficient limsup bs( )/deg( )2

d

f

0.9

f

Figure 2: (a) Explicit feasible Chebyshev–Faber truncation polynomials pd ∈ Pd (R, 1) constructed
in Section 4 at R′ = 1.995 (strictly satisfying ∥pd ∥D < 2d , reaching p′710 (1)/7102 = 0.83051 vs.
µ∗ (2) = 0.83312) and R′ = 1.900 (reaching 0.77889 vs. µ∗ (1.9) = 0.7793); inset: exponential decay
of the negative Laurent tail ∥pd − Re Bd ∥[−1,1] down to 10−12 by d = 40. (b) Asymptotic Boolean
block-sensitivity constant progression, showing Theorem 1.3’s bound c∗ µ∗ (2) = 0.50944 alongside
the 1/2 benchmark.

5

Boolean Block-Sensitivity Corollary (Theorem 1.3)

To keep Theorem 1.3 completely self-contained, we prove the 2d -granular Krawtchouk unit-disk
bound, an elementary zero-counting lemma for alternating non-strict nodes, and the complete
coupled local-cosine minimax reduction directly from Lemma 3.3 and Proposition 3.4.
Lemma 5.1 (Boolean Unit-Disk Complexification). Let f : {0, 1}N → {0, 1} be a Boolean function
of real polynomial degree d = deg(f ) ≥ 1 and block sensitivity n = bs(f ) > d. Let p(k) (0 ≤ k ≤ n)
be its Minsky–Papert
symmetrization over n disjoint sensitive blocks at an input x0 , and set
n(1−z) 
q(z) := 2p 2
− 1. Then deg(q) ≤ d, q(1) = −1, q(1 − 2/n) = +1, |q(1 − 2k/n)| ≤ 1 for
0 ≤ k ≤ n, and for every z ∈ D,
 2 
d
d−1
|q(z)| ≤ 1 + 2
exp
.
(39)
n−d
n
Proof. Restricting f to the n disjoint sensitive
blocks
P
Q yields a Boolean function g : {0, 1} →
{0, 1} of degree ≤ d. Expanding g(y) = |T |≤d cT i∈T yi (cT ∈ Z by Möbius inversion) and

substituting yi =

1−χ{i} (y)
shows that every Fourier–Walsh coefficient satisfies gb(S) ∈ 2−d Z. Hence
2

18


P
|b
g (S)| ≤ 2d gb(S)2 for all S. Letting Fj := |S|=j gb(S) and µ := F0 = E[g] ∈ [0, 1], Parseval’s
identity gives
d
X
X
X
|Fj | ≤
|b
g (S)| ≤ 2d
gb(S)2 = 2d µ(1 − µ) ≤ 2d−2 .
j=1

S̸=∅

S̸=∅

Averaging χS over all weight-k inputs produces the normalized Krawtchouk polynomial Rj (z) :=

P
Pn
j
Kj ( n(1−z)
; n)/ nj , so q(z) = (2F0 − 1) + 2 dj=1 Fj Rj (z). Differentiating
j=0 Kj (k; n)t =
2
(1 − t)k (1 + t)n−k yields the three-term recurrence (n − j)Rj+1 (z) = nzRj (z) − jRj−1 (z) with
R0 (z) = 1, R1 (z) = z. By induction on j, every |z| ≤ 1 satisfies |Rj (z)| ≤ Sj (1), where
S0 (1) = S1 (1) = 1 and (n − j)Sj+1 (1) = nSj (1) + jSj−1 (1). Since Sj (1) is non-decreasing,
Sj+1 (1) ≤ n+j
n−j Sj (1), whence
!

 2 
d−1
d−1
d−1
X
Y n+m
Y
2m
2m
d
≤ exp
≤ exp
.
Sd (1) ≤
=
1+
n−m
n−m
n−d
n−d
m=0
m=0
m=0

P
d2
Thus |q(z)| ≤ |2F0 − 1| + 2 dj=1 |Fj |Sd (1) ≤ 1 + 2d−1 exp n−d
for all z ∈ D.
Lemma 5.2 (Even-Function Zero Count at Alternating Non-Strict Nodes). Let h : R → R be
a non-identically-zero 2π-periodic even real-analytic function. Suppose there exist m + 1 strictly
ordered nodes 0 < t0 < t1 < · · · < tm = π such that (−1)j h(tj ) ≥ 0 for all 0 ≤ j ≤ m, and such
that whenever h(tj ) = 0 at an interior node 1 ≤ j ≤ m − 1 we also have h′ (tj ) = 0. Then h has at
least 2m zeros (counted with multiplicity) on [0, 2π).
Proof. Assign to each open interval Ij := (tj−1 , tj ) (1 ≤ j ≤ m) a zero weight as follows: if
h(tj−1 ) ̸= 0 and h(tj ) ̸= 0, then h(tj−1 )h(tj ) < 0 so Ij contains at least one zero of h (weight 1);
if h(tj ) = 0 at an interior node 1 ≤ j ≤ m − 1, then h′ (tj ) = 0 gives multiplicity ≥ 2, contributing
weight 1 to Ij and weight 1 to Ij+1 ; if h(t0 ) = 0 (resp. h(π) = 0), then t0 ∈ (0, π) contributes
weight 1 to I1 (resp. h being even forces h′ (π) = 0, so tm = π has multiplicity ≥ 2, contributing
weight 1 to Im and weight 1 to its reflection (−π, −tm−1 )). Every interval Ij (1 ≤ j ≤ m) receives
weight at least 1, and no zero is double-counted: zeros in (0, π) contribute at least m − 1h(π)=0 to
(0, π), hence at least 2m − 21h(π)=0 to (−π, 0) ∪ (0, π) by evenness, plus at least 21h(π)=0 at π,
totaling at least 2m zeros with multiplicity on (−π, π].
Proof of Theorem 1.3. Let α := lim supdeg(f )→∞ bs(f )/ deg(f )2 . If α ≤ 1/2, then (14) holds
trivially since c∗ µ∗ (2) > 509/1000 > 1/2. Assume therefore that α > 1/2, and pick a sequence
{fk }k≥1 of Boolean functions with dk = deg(fk ) → ∞ and nk = bs(fk ) satisfying limk→∞ nk /d2k =
d2

k
α > 1/2. For all sufficiently large k we have nk > 12 d2k + dk , so nk −d
< 2. Let qk be the rescaled
k
symmetrization of Lemma 5.1, set Mk := ∥qk ∥[−1,1] ≥ 1, ϕk := arccos(1/Mk ) ∈ [0, π/2), and
pk := qk /Mk . By Lemma 5.1, |qk (z)| ≤ C1 · 2dk on D where C1 := 1 + e2 , so pk ∈ Pdk (2, C1 ) and
Lemma 3.1 yields
|pk (ζ)| ≤ C1 edk V2 (ζ)
∀ζ ∈ C.
(40)

Fix any ε ∈ (0, 1/8) and fix δ as in Section 3 for R = 2. Let Bdk and Φdk be the discretized
Blaschke product and phase at R = 2 with Sk = ⌊(1 − ε) marc4 (2) dk ⌋, and set mk := dk − 4Sk and
Dk := maxθ∈[0,2π] Φ′dk (θ). By (27) and (10),

Dk
= θ∗ (2) + ε 1 − θ∗ (2) ,
k→∞ dk
lim

1
min Φ′dk (θ) ≥ µ∗ (2) dk
2
θ∈[0,2π]

(for all large k).

(41)

2π
Step 1: Verification of Lemma 3.3 for small affine shifts. For any angle γ ∈ [0, µ∗ (2)
dk ],
γ
define the affine shift σγ−1 (z) := 2z+1−cos
(which maps [−1, cos γ] bijectively onto [−1, 1] with
1+cos γ
−1
−1
σγ (−1) = −1 and σγ (cos γ) = +1) and the shifted Laurent polynomial


1
Rk,γ (w) := pk σγ−1 z(w) ,
z(w) = (w + w−1 ).
2

19


Observe that Rk,γ (eiθ ) ∈ R for all θ ∈ R (note that Lemma 3.3 does not require |Rk,γ (eiθ )| ≤ 1 on
|w| = 1). On the compact contour ∂Nδ ⊂ {|w| > 1}, the image z(∂Nδ ) lies at strictly positive
(z)
distance from [−1, 1] ∪ Γr∗ (2) , so V2 is smooth (and hence Lipschitz with a finite constant Lδ ) on a
compact neighborhood of z(∂Nδ ), and |z(w)| ≤ Kδ on ∂Nδ . Since
σγ−1 (z(w)) − z(w) =

1 − cos γ
γ2
|1 − z(w)| ≤
(1 + Kδ ) = Oδ (d−2
k ),
1 + cos γ
2

evaluating (40) at ζ = σγ−1 (z(w)) yields, for all sufficiently large k and all w ∈ ∂Nδ ,


|Rk,γ (w)| ≤ C1 exp dk V2 (z(w)) + Lδ Oδ (d−2
)
≤ 2C1 edk V2 (z(w)) .
k
2π
Thus Rk,γ satisfies (28) with C0 = 2C1 (uniformly in γ ∈ [0, µ∗ (2)
dk ]). By Lemma 3.3, there exists
2π
k0 = k0 (ε, δ) such that for every k ≥ k0 , every γ ∈ [0, µ∗ (2) dk ], every λ ≥ 1, and every ψ ∈ R, the

difference λ cos(Φdk (θ) + ψ) − Rk,γ (eiθ ) either vanishes identically or has at most 2mk zeros (with
multiplicity) on [0, 2π).
Step 2: Coupled inequalities for (nk , Dk , ϕk ) at k ≥ k0 . Let 0 = τ0 < τ1 < · · · < τmk = π
denote the unique nodes with Φdk (τj ) = jπ. Note that for any y ∈ [−1, cos γ], σγ−1 (y) ∈ [−1, 1]
and hence |Rk,γ (eiθ )| ≤ 1 whenever θ ∈ [γ, π]. Recall the elementary trigonometric function
sin(∆/2)
g(γ, ∆) := cos γ−cos(γ+∆)
= sin(γ+∆/2)
, which is strictly increasing in both γ and ∆ on
1+cos γ
cos2 (γ/2)
{γ ≥ 0, ∆ > 0, γ + ∆ < π/2} because


 1
cos γ+∆
∂ sin(γ + ∆/2)
∂ 
2
sin(γ + ∆/2) sin(∆/2) = sin(γ + ∆) > 0,
=
> 0.
∂∆
2
∂γ
cos2 (γ/2)
cos3 (γ/2)
For every k ≥ k0 :
π
(1) Endpoint jump: Let γk ∈ [0, τ1 /2) satisfy Φdk (γk ) = ϕk < π/2 (so γk < µ∗ (2)
dk by (41)),
γk
and let θ1,k ∈ (γk , π) satisfy cos γk − cos θ1,k = 1+cos
, i.e., σγ−1
(cos θ1,k ) = 1 − 2/nk . We
nk
k
claim Φdk (θ1,k ) ≥ π − ϕk . Suppose for contradiction that Φdk (θ1,k ) < π − ϕk . Pick η > 0
small enough that Mη := Mk + η, ϕη := arccos(1/Mη ) > ϕk , and a tiny ν > 0 yield γ
e with
2π
e
e
Φdk (e
γ ) = ϕη + ν < π/2 (still ≤ µ∗ (2) dk ) and corresponding θ1 still satisfying Φdk (θ1 ) < π − ϕη .
Consider the even function

h(θ) := −

Mη
cos Φdk (θ) − Rk,eγ (eiθ ),
Mk

which satisfies Lemma 3.3 with λ = Mη /Mk > 1 and ψ = π. Evaluating h at the mk + 2
strictly ordered points 0 < γ
e < θe1 < τ1 < τ2 < · · · < τmk = π:
M

1−Mη cos(ϕη +ν)
> 0;
Mk
M
M
cos
ϕ
−1
η
η
η
1
 h(θe1 ) = − Mk cos(Φdk (θe1 )) − Mk <
= 0;
Mk
−1
 h(e
γ ) = − Mkη cos(ϕη + ν) − M
=
k

M

e we have |Rk,eγ (eiτj )| ≤ 1, so (−1)j+1 h(τj ) ≥ Mkη − 1 =
 for every 1 ≤ j ≤ mk : since τj > γ
η
Mk > 0.
By the Intermediate Value Theorem, h has at least mk + 1 distinct zeros in (0, π) and hence
at least 2mk + 2 zeros on [0, 2π), contradicting Step 1. Thus Φdk (θ1,k ) ≥ π − ϕk . Because
ϕk
k
Φ′dk ≤ Dk , we have γk ≥ D
and ∆k := θ1,k − γk ≥ π−2ϕ
Dk . Since γk = O(1/dk ) and nk → ∞,
k
we have θ1,k < π/2 for large k, so monotonicity of g gives

π/2−ϕk 
π
sin 2D
sin
1
D
k
= g(γk , ∆k ) ≥
.
 k
ϕ
k
2
nk
cos
2Dk

20

(42)


(2) Boundary-interval overshoot: Suppose Mk > 1 is attained at some y∗ ∈ (−1, −1 + 2/nk ) ∪
(1 − 2/nk , 1). Replacing qk (y) by qk (−y) if y∗ < 0 and by −qk (y) if qk (y∗ ) = −Mk (both
preserve Pdk (2, C1 ) and the grid bounds |qk (1 − 2j/nk )| ≤ 1), assume y∗ ∈ (1 − 2/nk , 1) and
2π
qk (y∗ ) = +Mk . Let γk ∈ (0, τ1 ) satisfy Φdk (γk ) = π − ϕk ∈ (π/2, π) (so γk < µ∗ (2)
dk ), let
−1
−1
θ∗ ∈ (γk , θ1,k ) satisfy σγk (cos θ∗ ) = y∗ , and let θ1,k satisfy σγk (cos θ1,k ) = 1 − 2/nk . We claim
Φdk (θ1,k ) ≥ π + ϕk . Suppose for contradiction that Φdk (θ1,k ) < π + ϕk < 2π = Φdk (τ2 ). Form
the even function
h(θ) := − cos Φdk (θ) − Rk,γk (eiθ ),
which satisfies Lemma 3.3 with λ = 1 and ψ = π. On the mk + 2 strictly ordered nodes
0 < γk < θ∗ < θ1,k < τ2 < τ3 < · · · < τmk = π:
 h(γk ) = − cos(π − ϕk ) − pk (1) ≥ M1k − M1k = 0 (since |qk (1)| ≤ 1);
 h(θ∗ ) = − cos Φdk (θ∗ ) − 1 ≤ 0, and if h(θ∗ ) = 0 then − cos Φdk (θ∗ ) = +1 (a local maximum
of − cos Φdk , where its derivative vanishes) and Rk,γk (eiθ∗ ) = +1 (a local maximum on
[γk , π], where its derivative also vanishes), so h′ (θ∗ ) = 0;
 h(θ1,k ) = − cos Φdk (θ1,k ) − pk (1 − 2/nk ) > cos ϕk − M1k = 0 (which in particular proves
h ̸≡ 0);
 for every 2 ≤ j ≤ mk : since τj > γk gives |Rk,γk (eiτj )| ≤ 1, we have (−1)j+1 h(τj ) =
1 − (−1)j+1 Rk,γk (eiτj ) ≥ 0, and if h(τj ) = 0 at any interior 2 ≤ j ≤ mk − 1 then h′ (τj ) = 0
because both terms are at an extremum.

By Lemma 5.2 (with m = mk + 1), h has at least 2mk + 2 zeros (with multiplicity) on [0, 2π),
2ϕk
k
contradicting Step 1. Hence Φdk (θ1,k ) ≥ π + ϕk , giving γk ≥ π−ϕ
Dk , ∆k ≥ Dk , and (for large
k, where θ1,k < π/2)

ϕk 
sin Dπk sin D
1
k
= g(γk , ∆k ) ≥
.
(43)
π−ϕk 
2
nk
cos 2Dk
(3) Interior-interval overshoot: Suppose Mk > 1 is attained at y∗ = cos θ∗ ∈ (1 − 2(j +
d
1)/nk , 1 − 2j/nk ) for some 1 ≤ j ≤ nk − 2. Because t 7→ dt
is
arccos(1 − 2t/nk ) = √ 1
t(nk −t)

symmetric about nk /2 and strictly decreasing on (0, nk /2], the distance from θ∗ to the nearer
grid endpoint θe ∈ {arccos(1 − 2j/nk ), arccos(1 − 2(j + 1)/nk )} satisfies
√
r
r
arccos(1 − 4/nk ) − arccos(1 − 2/nk )
2
1
2−1
|θe − θ∗ | ≤
= arcsin
− arcsin
≤√
.
2
nk
nk
nk − 2
√
√
√
√
Since Dk / nk − 2 → (θ∗ (2) + O(ε))/ α < 2 < π/( 2 − 1), we have Dk |θe − θ∗ | < π for all
large k. Applying Proposition 3.4(b) to ±pk at θ∗ (chosen so ±pk (cos θ∗ ) = 1 = cos 0) gives
cos ϕk = 1/Mk ≥ ±pk (cos θe ) ≥ cos(Dk |θe − θ∗ |), whence
√
Dk ( 2 − 1)
ϕk ≤ √
.
(44)
nk − 2
Step 3: Passage to the limit (k → ∞ first, then ε ↓ 0). With ε ∈ (0, 1/8) still fixed, pass to
a subsequence along which ϕk → ϕ∞ ∈ [0, π/2] and one of the three regimes holds for all k: (I)
Mk = 1 (ϕk = 0), (II) boundary overshoot (43), or (III) interior overshoot (44). Set
nk
α
=
2 > 0.
2
k→∞ Dk
θ∗ (2) + ε(1 − θ∗ (2))

βε := lim

ϕk
Multiplying (42) by Dk2 and letting k → ∞ gives β1ε ≥ π2 ( π2 − ϕ∞ ) (since cos2 ( 2D
) → 1 and
k
u
Dk sin( Dk ) → u), i.e.,
2
(if ϕ∞ < π/2).
(45)
βε ≤
π(π/2 − ϕ∞ )

21


In Regime (I), ϕ∞ = 0, so (45) gives βε ≤ π42 < c∗ . In Regime (II), multiplying (43) by Dk2 and
letting k → ∞ gives β1ε ≥ πϕ∞ (which also forces ϕ∞ ≤ πβ1 ε ). Let ϕ∗ :=

√
√2−1 = 0.529699 . . . < π/2,
c∗

2
where π(π/2−ϕ
= c∗ and πϕ1 ∗ = 0.60095 . . . < c∗ : if ϕ∞ ≤ ϕ∗ then (45) gives βε ≤ c∗ , while if
∗)
√

ϕ∞ > ϕ∗ then βε ≤ πϕ1∞ < πϕ1 ∗ < c∗ . In Regime (III), letting k → ∞ in (44) gives ϕ∞ ≤ √2−1
: if
β

ε
√
2
√2−1 = ϕ∗ < π/2, whence (45) forces βε <
=
c
,
a
contradiction.
∗
c∗
π(π/2−ϕ∗ )
2
Thus βε ≤ c∗ in all three regimes, so α ≤ c∗ θ∗ (2) + ε(1 − θ∗ (2)) . Since ε ∈ (0, 1/8)
was arbitrary, letting ε ↓ 0 yields α ≤ c∗ θ∗ (2)2 = c∗ µ∗ (2). Substituting Huang’s theorem
deg(f ) ≤ s(f )2 [5] gives (15). Finally, the certified enclosures r∗ (2) ∈ (3015/10000, 3020/10000),

βε > c∗ , then ϕ∞ <

µ∗ (2) ∈ (8328/10000, 8334/10000), and c∗ ∈ (611489/1000000, 611490/1000000) (Section 6) prove
509/1000 < c∗ µ∗ (2) < 5097/10000 (with 12-digit evaluation c∗ µ∗ (2) = 0.5094434657 . . .).

6

Dual-Layer Verification and Open Problems

All exact algebraic identities and rational numerical enclosures in this paper are independently
verified in the public MIT-licensed repository github.com/lluiseriksson/exact-disk-markovgrotzsch-bounds (release tag v1.0.0, commit 6c390ead6c130521df2130b8592af64a6b8e6a1f, GitHub
Actions CI green):
Layer 1. AST-audited zero-float exact-Q Python (verify m12 zero float.py, test m12
verify.py): Passes pytest -v -W error (4/4 tests) and a strict self-AST audit
(ast audit zero float == (0, 0, []), guaranteeing zero floating-point literals, zero
float/numpy/scipy imports; only fractions.Fraction and math.isqrt). Using outwardrounded exact rational interval arithmetic on the desingularized rational integral (21), it
certifies:

r∗ (3/2) ∈ (570/1000, 573/1000),

µ∗ (3/2) ∈ (505/1000, 510/1000),

r∗ (9/5) ∈ (402/1000, 405/1000),

µ∗ (9/5) ∈ (718/1000, 722/1000),

r∗ (2) ∈ (3015/10000, 3020/10000),
r∗ (11/5) ∈ (194/1000, 197/1000),

µ∗ (2) ∈ (8328/10000, 8334/10000),
µ∗ (11/5) ∈ (925/1000, 928/1000),

together with c∗ µ∗ (2) ∈ (509/1000, 510/1000) (strictly above 1/2 and strictly below the
prior 0.54362).
Layer 2. Standalone pure-Init Lean 4.36.0 (DiskMarkovGrotzsch.lean, AuditAxioms.lean):
Compiles cleanly under lean -DwarningAsError=true with zero external libraries, zero errors, zero warnings, zero sorryAx, zero Lean.ofReduceBool, and zero Lean.trustCompiler
across 19 audited theorems covering the conformal map ring identities (conformal sum
poly, conformal diff poly, one minus x poly), the master Bernstein-density cancellation (bernstein density master cancellation), global interior monotonicity (bernstein
factor upper le one, bernstein factor lower ge mu, mu strictly decreasing), residue
normalization and imaginary-axis positivity (residue normalization at minus r, imag
axis tangent product lt one), arc-density positivity and midpoint relation (outer
minus inner sq diff, arc midpoint density relation), Blaschke unit-circle and Rouché
zero-counting identities (blaschke factor unit circle eq, rouche unit circle zero cap),
near-1 scaling (near one mu identity), and all certified rational benchmark comparisons (mu star R2 upper at 3015, mu star R2 lower at 3020, c star mu2 beats mission11
and gt half, sharp benchmarks beat mission11).
Scope of Machine Verification. To maintain full intellectual transparency: Lean 4.36.0
mechanizes the exact polynomial ring identities, algebraic cancellation of β∗ (x; r)2 , monotonicity
22


inequalities, unit-circle modulus and zero-counting accounting, and certified rational inequalities,
while exact-Q Python certifies the outward-rounded interval enclosures for the elliptic integral Λ(r)
at the four benchmark radii. Standard complex-analytic theorems (Schwarz reflection, Frostman’s
equilibrium theorem, the Maximum Principle, Rouché’s theorem, and Cauchy’s integral formula)
are proved analytically in Sections 2–5. Numerical figures (Figures 1–2) and floating-point tables
are generated by make figures m12.py for illustration only and are not used in any proof.
Open Problems. The sharp resolution of the first-derivative disk-constrained problem opens
two natural next frontiers:
Open Problem 6.1 (Higher-Order Disk-Constrained
Markov Brothers’ Constants). For every
√
fixed order k ≥ 2 and every R ∈ (1, 1 + 2), determine the exact sharp asymptotic k-th derivative
constant
|p(k) (±1)|
µ∗k (R) := lim
sup
.
d→∞ p∈Pd (R,C) d2k /(2k − 1)!!
By analogy with Totik’s higher-derivative asymptotics on real compact sets [11], does µ∗k (R) =
µ∗ (R)k = cosk (αR /2) hold for all k ≥ 2?
Open Problem 6.2 (Breaking 1/2 for Boolean Block Sensitivity Beyond Pure Unit-Disk Derivative
Compression).
Theorem 1.3 shows that the sharp unit-disk derivative compression factor θ∗ (2) =
p
µ∗ (2) = 0.91275 . . . combined with the minimax reduction constant c∗ stops at c∗ µ∗ (2) =
0.50944 . . . > 1/2. Two natural mechanisms could push the asymptotic constant below 1/2: (i)
coupling the discrete grid constraint {1 − 2k/n} directly with the unit-disk constraint D into a
single extremal problem rather than passing through the intermediate constant c∗ , or (ii) replacing
D by a non-circular domain such as a Bernstein ellipse Eρ where the 2d -granular Krawtchouk
series obeys a non-constant external field QBool (z) < log 2 near z = ±1.

References
[1] S. Bernstein, Sur l’ordre de la meilleure approximation des fonctions continues par des
polynômes de degré donné, Mém. Acad. Roy. Belg. 4 (1912), 1–103.
[2] P. Borwein and T. Erdélyi, Polynomials and Polynomial Inequalities, Graduate Texts in
Mathematics, vol. 161, Springer-Verlag, New York, 1995.
[3] L. Eriksson, Exact sharp univariate Chebyshev–Markov bounds for Boolean block sensitivity,
AIRR Record ARR-2026-29QE0DRE749P89CT (2026).
[4] L. Eriksson, Breaking the univariate symmetrization barrier for block sensitivity via Boolean
unit-disk complexification and Blaschke–Chebyshev Rouché zero-counting, AIRR Record
ARR-2026-0N9PDGZDNC8NQBTW (2026).
[5] H. Huang, Induced subgraphs of hypercubes and a proof of the Sensitivity Conjecture, Annals
of Mathematics 190 (2019), no. 3, 949–955.
[6] A. A. Markov, On a question of D. I. Mendeleev, Zap. Imp. Akad. Nauk St. Petersburg 62
(1889), 1–24.
[7] N. Nisan and M. Szegedy, On the degree of Boolean functions as real polynomials,
Computational Complexity 4 (1994), no. 4, 301–313.
[8] N. V. Proskurin, On the degree and sensitivity of Boolean functions, preprint,
arXiv:2101.08600 (2021).

23


[9] E. B. Saff and V. Totik, Logarithmic Potentials with External Fields, Grundlehren der
mathematischen Wissenschaften, vol. 316, Springer-Verlag, Berlin, 1997.
[10] G. Szegő, Über einen Satz des Herrn Serge Bernstein, Schriften der Königsberger Gelehrten
Gesellschaft 5 (1928), 59–70.
[11] V. Totik, Polynomial inverse images and polynomial inequalities, Acta Mathematica 187
(2001), no. 1, 139–160.
[12] J. Wellens, Relationships between the number of inputs and other complexity measures of
Boolean functions, Discrete Analysis 2022:21 (2022), 1–22.

24
