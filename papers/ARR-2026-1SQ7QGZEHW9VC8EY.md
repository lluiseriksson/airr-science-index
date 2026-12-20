# Exact Resolution of Barnard-Steinerberger's L^1-L^2 Autocorrelation Inequality: Coupled Delay-Differential Extremizer, Global Optimality, and Uniqueness

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1SQ7QGZEHW9VC8EY/](https://airr.science/papers/ARR-2026-1SQ7QGZEHW9VC8EY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1SQ7QGZEHW9VC8EY/ARR-2026-1SQ7QGZEHW9VC8EY-v1.pdf](https://airr.science/papers/ARR-2026-1SQ7QGZEHW9VC8EY/ARR-2026-1SQ7QGZEHW9VC8EY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1SQ7QGZEHW9VC8EY` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Analysis, Number Theory, Combinatorics
- **Keywords:** Barnard-Steinerberger inequality, autocorrelation inequality, sharp constant, delay-differential equation, Riesz rearrangement, Burchard theorem, additive combinatorics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 8.73/10 (8★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24993306](https://doi.org/10.5281/zenodo.24993306) · **ARK:** [ark:/77985/a1arr20261sq7qgzehw9vc8ey.v1](https://n2t.net/ark:/77985/a1arr20261sq7qgzehw9vc8ey.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Resolution of Barnard-Steinerberger's L^1-L^2 Autocorrelation Inequality: Coupled Delay-Differential Extremizer, Global Optimality, and Uniqueness. AIRR.SCIENCE, ARR-2026-1SQ7QGZEHW9VC8EY (v1). https://airr.science/papers/ARR-2026-1SQ7QGZEHW9VC8EY/ https://doi.org/10.5281/zenodo.24993306

```bibtex
@article{arr_2026_1sq7qgzehw9vc8ey,
  author  = {Lluis Eriksson},
  title   = {{Exact Resolution of Barnard-Steinerberger's L^1-L^2 Autocorrelation Inequality: Coupled Delay-Differential Extremizer, Global Optimality, and Uniqueness}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1SQ7QGZEHW9VC8EY (v1)},
  url     = {https://airr.science/papers/ARR-2026-1SQ7QGZEHW9VC8EY/},
  doi     = {10.5281/zenodo.24993306},
}
```

## Abstract

We determine the exact sharp constant C3* and classify all extremizers of the third autocorrelation inequality on the real line introduced by Barnard and Steinerberger (J. Number Theory 210, 2020): int_{-1/2}^{1/2} int_R f(x) f(x+t) dx dt <= C3* ||f||_1 ||f||_2. Closing the entire standing gap [0.80558, 0.87] left by Barnard-Steinerberger (0.91), Madrid-Ramos (Comm. Pure Appl. Anal. 20, 2021, 0.87), and de Dios Pont-Madrid (2021), we prove that C3* = sqrt(2(1 + 2(t*)^2)) / (2(1 - t*/sqrt(2) + t* arctan t*)) = 0.80558985192073900288..., where t* = 0.17853938778467627772... is the unique root in (0, 1/sqrt(2)) of the strictly increasing transcendental equation G(t) = (pi - 4 arctan(sqrt(2) t) + 2 sqrt(2) arctan t)(1 + 2t^2) - 4(1 - sqrt(2) t + t arctan t)(1 - t/sqrt(2) + t arctan t) = 0. The unique extremizer (up to translation and nonzero scaling) is an explicit continuous, even, compactly supported piecewise-trigonometric function f* on [-a*, a*] (a* = 0.54710753239112225529...) oscillating at frequency sqrt(2) omega* on the core [0, delta*] and coupled wings [1/2 - delta*, a*] and at frequency omega* on the middle plateau [delta*, 1/2 - delta*]. The self-contained proof combines Helly-Vitali-Fatou existence, exact support localization 1/2 < a < 3/4 via a non-circular parabola bootstrap g_cap(x) = (1 - 4x^2)_+ (J = sqrt(6627/10240) > 4/5), Regime II exclusion (pi < 4), sigma-finite Choquet-Favard convexity, and an explicit SOS contradiction 13/8*(M2 - M3)^2 + 9/4*M3^2 > 0 for a >= 3/4; exact delay-ODE integration with I2 = A^2 cancellation; a fully analytic proof of G'(t) > 2/5 > 0; and uniqueness via Burchard's strict-triangle Riesz equality theorem enabled by 2a* > 1. We also establish the sharp [-L, L] scaling law sqrt(2L) C3* and an asymptotically sharp discrete additive-combinatorial corollary, backed by 55 constructive Init-only Lean 4.36.0 theorems (zero sorry, zero Classical.choice), an AST-pure zero-float exact-Q 50-digit verifier (10/10 PASS), and an adversarial pytest suite (8/8 PASS).

## Full Text

AIRR.SCIENCE · ARR-2026-1SQ7QGZEHW9VC8EY v1 [math.CA] 13 Dec 2026

Exact Resolution of Barnard–Steinerberger’s L1–L2
Autocorrelation Inequality: Coupled Delay-Differential
Extremizer, Global Optimality, and Uniqueness
Lluis Eriksson
December 8, 2026
Abstract
We determine the exact sharp constant C3∗ and classify all extremizers of the third
autocorrelation inequality on the real line introduced by Barnard and Steinerberger (J.
Number Theory 210, 2020):
Z 1/2 Z
f (x) f (x + t) dx dt ≤ C3∗ ∥f ∥L1 (R) ∥f ∥L2 (R)
∀ f ∈ L1 (R) ∩ L2 (R).
−1/2

R

Barnard and Steinerberger established C3∗ ≤ 0.91, Madrid and Ramos (Comm. Pure Appl.
Anal. 20, 2021) improved the upper bound to C3∗ ≤ 0.87, and de Dios Pont and Madrid (2021)
proved the existence of extremizers with numerical lower estimate ≈ 0.80558. We resolve the
problem completely by proving that
q

2 1 + 2(t∗ )2

C3∗ =
∗
2 1 − √t 2 + t∗ arctan t∗
= 0.80558985192073900288930943332093377788851821226839 . . . ,
√
where t∗ = 0.17853938778467627772 . . . is the unique root in (0, 1/ 2) of the strictly increasing
transcendental equation
√
√

G(t) := π − 4 arctan( 2 t) + 2 2 arctan t (1 + 2t2 )


√

t
√
− 4 1 − 2 t + t arctan t 1 −
+ t arctan t = 0.
2
The unique extremizer (up to translation and nonzero scaling) is an explicit continuous,
even, compactly supported√piecewise-trigonometric function f ∗ on [−a∗ , a∗ ] (a∗ ≈ 0.54710753)
oscillating at frequency 2 ω ∗ on the core [0, δ ∗ ] and coupled wings [ 12 − δ ∗ , a∗ ], and at
frequency ω ∗ on the middle plateau [δ ∗ , 21 − δ ∗ ], where δ ∗ = a∗ − 12 and ω ∗ ≈ 2.65201907.
Our proof is completely self-contained and proceeds in four steps: (i) a direct Helly–Fatou–
Riesz existence and unconstrained Euler–Lagrange regularity theorem; (ii) exact support
localization 12 < a < 34 , combining a non-circular quadratic polynomial bootstrap g∩ (x) =
p
(1 − 4x2 )+ (J (g∩ ) = 6627/10240 > 45 ), an exact two-line Regime II exclusion reducing
to π < 4, a Stieltjes/Choquet–Favard convexity inequality on [ 12 , a], and an explicit sum-of9
3
2
2
squares exclusion 13
8 (M2 − M3 ) + 4 M3 > 0 for a ≥ 4 ; (iii) exact integration of the coupled
1+2t2
three-region delay-differential system, revealing an exact cancellation I2 = A2 = 2(1+t
2)
that collapses the infinite-dimensional variational problem to G(t)
=
0;
and
(iv)
a
fully
√
analytic proof of global strict monotonicity G′ (t) > 52 > 0 on [0, 1/ 2] plus uniqueness via
sign constancy and Burchard’s strict-triangle√Riesz equality theorem enabled by 2a∗ > 1.
We also deduce the sharp [−L, L] scaling law 2L C3∗ and an asymptotically sharp discrete
additive-combinatorial inequality for sequences and finite integer sets. Independently of
the analytic proof, all algebraic, convexity-kernel, SOS, delay-ODE cancellation, elementary
triangle-inequality arithmetic, and certificate-comparison steps are mechanically verified
by 55 constructive Init-only Lean 4.36.0 theorems (zero sorry, zero Classical.choice),
complemented by an AST-pure zero-float exact-Q verifier certifying 50-digit rational enclosures
and the sharper bound G′ (t) ≥ 3.2288 > 3 across 128 rational slices.

1


Table 1: Historical evolution of upper and lower bounds for the optimal constant C3∗ in (1).
Source

Method

Lower

Young’s inequality (trivial)
Optimal interval 1[−3/8,3/8]
Barnard & Steinerberger (2020) [1]
Madrid & Ramos (2021) [7]
de Dios Pont & Madrid (2021) [4]
Bootstrap parabola (1 − 4x2 )+ (Lem. 2.1)
This work (Theorem 1.1)

⟨f, Kf ⟩ ≤ min(∥f ∥21 , ∥f ∥22 )
4
Exact evaluation 3√
3
1
2
Fourier / L –L localization
Sharp Hausdorff–Young duality
Existence + numerical
p grid
Polynomial integral 6627/10240
Coupled delay-ODE + SOS

—
1.0000
0.7698
—
0.80
0.91
—
0.87
≈ 0.8056 —
0.8045
—
Exact 0.80558985 . . .

1

Upper

Introduction and Main Results

Autocorrelation and autoconvolution inequalities on the real line capture the continuous extremal
structure of classical additive-combinatorial objects, including Sidon sets, B2 [g] sets, and difference
bases [5, 8, 3]. In their influential paper [1], Barnard and Steinerberger isolated three fundamental
convolution inequalities on R whose optimal constants remain challenging despite elementary trivial
bounds. The third inequality bounds the windowed mean autocorrelation of f ∈ L1 (R) ∩ L2 (R)
against the mixed norm ∥f ∥L1 (R) ∥f ∥L2 (R) :
Z 1/2 Z
−1/2 R

f (x) f (x + t) dx dt ≤ C3∗ ∥f ∥L1 (R) ∥f ∥L2 (R) .

Define the symmetric integral operator (Kf )(x) :=
scale- and translation-invariant Rayleigh quotient
⟨f, Kf ⟩
J (f ) :=
=
∥f ∥1 ∥f ∥2

(1)

R x+1/2

x−1/2 f (y) dy = (f ∗ 1[−1/2,1/2] )(x) and the

R 1/2 R

−1/2 R f (x) f (x + t) dx dt

∥f ∥L1 (R) ∥f ∥L2 (R)

,

f ∈ L1 (R) ∩ L2 (R) \ {0},

(2)

so that C3∗ := supf ̸=0 J (f ). Young’s convolution inequality yields the trivial bound C3∗ ≤ 1, since
⟨f, Kf ⟩ ≤ ∥f ∥21 and ⟨f, Kf ⟩ ≤ ∥f ∥22 imply ⟨f, Kf ⟩ ≤ ∥f ∥1 ∥f ∥2 . Barnard and Steinerberger [1]
proved the first nontrivial improvement C3∗ ≤ 0.91 and noted via test functions that C3∗ > 0.80.
Madrid and Ramos [7] linked (1) to the sharp Hausdorff–Young inequality and a dual Fourier
formulation, lowering the standing upper bound to C3∗ ≤ 0.87. Shortly thereafter, de Dios Pont
and Madrid [4] established the existence of extremizers for a broad class of autocorrelation weights
(including 1[−1/2,1/2] ) and reported a numerical approximation ≈ 0.80558, leaving the exact value
of C3∗ , the analytic form of the extremizer, and uniqueness open.
In this paper we close the entire gap [0.80558, 0.87] and solve (1) completely.
Theorem 1.1 (Exact Sharp Constant and Explicit Extremizer). For every f ∈ L1 (R) ∩ L2 (R),
Z 1/2 Z
−1/2 R

f (x) f (x + t) dx dt ≤ C3∗ ∥f ∥L1 (R) ∥f ∥L2 (R) ,

where the sharp constant C3∗ is given explicitly by
q

C3∗

=

2 1 + 2(t∗ )2
∗


2 1 − √t 2 + t∗ arctan t∗

(3)


= 0.80558985192073900288930943332093377788851821226839 . . . ,
√
and t∗ ∈ (0, 1/ 2) is the unique root of the strictly increasing function
G(t) := ω(t)(1 + 2t2 ) − 4 P (t) Q(t),
2

(4)


with
√
√
ω(t) := π − 4 arctan( 2 t) + 2 2 arctan t,
√
t
P (t) := 1 − 2 t + t arctan t,
Q(t) := 1 − √ + t arctan t.
2
∗

t∗
2(1+(t∗ )2 )

(6)

r

1+2(t∗ )2
, and c∗ :=
2(1+(t∗ )2 )
, define the even continuous function f ∗ : R → [0, 1] supported on [−a∗ , a∗ ] by

Setting ϕ∗ := arctan t∗ , ω ∗ := ω(t∗ ), δ ∗ := √ϕ2 ω∗ , a∗ := 12 + δ ∗ , A∗ :=
√

(5)


√ ∗

cos(
2 ω |x|),



i
h


A∗ cos ω ∗ (|x| − 1 ) − sin ω ∗ (|x| − 1 ) ,


4
4


√ ∗ 1

∗
1
∗
√
f (x) := c +
sin 2 ω ( 2 − |x|) ,

2


√




c∗ − √12 sin 2 ω ∗ (|x| − 21 ) ,






0,

0 ≤ |x| ≤ δ ∗ ,
δ ∗ ≤ |x| ≤ 12 − δ ∗ ,
1
1
∗
2 − δ ≤ |x| ≤ 2 ,

(7)

1
∗
2 ≤ |x| ≤ a ,

|x| ≥ a∗ .

Then f ∗ attains equality in (1), i.e., J (f ∗ ) = C3∗ .
Theorem 1.2 (Complete Classification of Extremizers). A nonzero function f ∈ L1 (R) ∩ L2 (R)
attains equality in (1) if and only if there exist α ∈ R\{0} and x0 ∈ R such that f (x) = α f ∗ (x−x0 )
for almost every x ∈ R.
Theorem 1.3 (General Window Scaling and Sharp Discrete Additive-Combinatorial Corollary).
(a) For every L > 0 and every f ∈ L1 (R) ∩ L2 (R),
Z L Z
−L R

f (x) f (x + t) dx dt ≤

√

2L C3∗ ∥f ∥L1 (R) ∥f ∥L2 (R) ,

with equality (for nonzero f ) if and only if f (x) = αf ∗ ((x − x0 )/(2L)) a.e. for some α ̸= 0,
x0 ∈ R.
(b) For every integer N ≥ 1 and every real sequence w ∈ ℓ1 (Z) ∩ ℓ2 (Z),
SN (w) :=

X X

wk wk+j +

|j|<N k∈Z

√
1X
wk (wk+N + wk−N ) ≤ C3∗ 2N ∥w∥ℓ1 (Z) ∥w∥ℓ2 (Z) . (8)
2 k∈Z

In particular, for every finite subset A ⊂ Z and every integer N ≥ 1,
√
#{(a, b) ∈ A2 : |a − b| < N } + 12 #{(a, b) ∈ A2 : |a − b| = N } ≤ C3∗ 2N |A|3/2 .
√
Moreover, the constant C3∗ 2 in (8) is asymptotically sharp as N → ∞:
SN (w)
√
= C3∗ .
N →∞ w∈ℓ1 (Z)\{0}
2N ∥w∥ℓ1 (Z) ∥w∥ℓ2 (Z)
lim

sup

Overview of the Proof Architecture. Rather than attacking (1) via Fourier-analytic duals
such as Hausdorff–Young (which lose sharpness because the kernel 1[−1/2,1/2] has sign-changing
Fourier transform sinc(ξ/2) and the extremizer has a sharp compactly supported free boundary),
we work directly in physical space on the symmetric decreasing rearrangement. In Section 2, we
give a short, self-contained existence and unconstrained Euler–Lagrange regularity proof showing
that any symmetric decreasing global maximizer f ∗ satisfies λf ∗ (x) + µ = (Kf ∗ )(x) on its support
[−a, a] and vanishes outside. Section 3 rigorously traps the support radius inside 12 < a < 34
3


Figure 1: (a) The exact piecewise-trigonometric extremizer f ∗ (x) normalized to f ∗ (0) = 1 on
[−a∗ , a∗ ] (a∗ ≈ 0.54711), displaying the three coupled analytic regions on [0, a∗ ] alongside the
bootstrap parabola (1 − 4x2 )+ (J ≈ 0.80447). (b) Exact verification of the unconstrained
Euler–Lagrange identity (Kf ∗ )(x) = λ∗ f ∗ (x) + µ∗ on [−a∗ , a∗ ] and strict exterior dominance
(Kf ∗ )(x) < µ∗ for |x| > a∗ .
using a non-circular polynomial bootstrap (J ((1 − 4x2 )+ ) = 6627/10240 > 45 ), a two-line exact
Regime II exclusion (π < 4), a Choquet–Favard convexity inequality on [ 12 , a], and an explicit
sum-of-squares contradiction for a ≥ 34 . Section 4 solves the resulting coupled delay-differential
1+2t2
system in closed form on 12 < a < 43 and uncovers the exact cancellation I2 = A2 = 2(1+t
2) .
′
Section 5 establishes global strict monotonicity G (t) > 3, complete uniqueness via Burchard’s
theorem, and Theorem 1.3. Section 6 documents our three-layer formal and exact-rational
verification stack.
p

2

Existence, Compactness, and Unconstrained Euler–Lagrange
Regularity

Although existence of extremizers was established in greater generality in [4], we include a brief,
completely self-contained proof tailored to Kf = f ∗ 1[−1/2,1/2] so that every step leading to
Theorem 1.1 is verified from first principles.
Lemma 2.1 (Non-Circular Parabola Bootstrap). Let g∩ (x) := (1 − 4x2 )+ on R (supported on
[− 12 , 21 ]). Then
8
47
2
∥g∩ ∥22 = ,
⟨g∩ , Kg∩ ⟩ =
,
∥g∩ ∥1 = ,
3
15
120
and therefore
r
6627
4
∗
C3 ≥ J (g∩ ) =
= 0.8044675063 . . . > .
10240
5
R 1/2

R 1/2

Proof. Direct polynomial integration gives ∥g∩ ∥1 = 2 0 (1 − 4x2 ) dx = 23 and ∥g∩ ∥22 = 2 0 (1 −
8
8x2 + 16x4 ) dx = 15
. On [− 21 , 21 ]2 , the condition |x − y| ≤ 21 fails precisely on the two congruent
triangles T+ = {0 < x < 12 , − 21 < y < x − 12 } and T− = −T+ . Substituting y = u − 12 gives
1 − 4y 2 = 4u − 4u2 , so
ZZ
T+

R x−1/2
−1/2

g∩ (x)g∩ (y) dy dx =

(1 − 4y 2 ) dy = 2x2 − 34 x3 , and
Z 1/2
0

4
1
1
1
1
19
(1 − 4x ) 2x − x3 dx =
−
−
+
=
.
3
12 48 20 72
720
2


2

4


19
47
19
Hence ⟨g∩ , Kg∩ ⟩ = ∥g∩ ∥21 − 2 · 720
= 49 − 360
= 120
, and

J (g∩ )2 =

(47/120)2
6627
16
=
>
(4/9)(8/15)
10240
25

since 6627 × 25 = 165675 > 163840 = 16 × 10240.
Theorem 2.2 (Existence, Compact Support, and Euler–Lagrange Equation). There exists an
even, continuous, nonincreasing function f ∗ : R → [0, ∞) supported on a compact symmetric
interval [−a, a] (a > 0) with f ∗ (x) > 0 for |x| < a and f ∗ (±a) = 0 that maximizes J globally
over L1 (R) ∩ L2 (R) \ {0}. Moreover, every symmetric decreasing global maximizer f ∗ normalized
to ∥f ∗ ∥1 = 1, with R := ∥f ∗ ∥2 and C := J (f ∗ ) = C3∗ , agrees a.e. with a continuous compactly
supported representative satisfying
f ∗ (x) =
where

C
> 0,
2R

λ :=

µ :=


1
(Kf ∗ )(x) − µ +
λ

CR
> 0,
2

(9)

∀ x ∈ R,

λ∥f ∗ ∥22 = µ∥f ∗ ∥1 .

2 λµ = C,
p

(10)

In particular, f ∗ ∈ C 1 (−a, a) with λ(f ∗ )′ (x) = f ∗ (x + 12 ) − f ∗ (x − 12 ) on (−a, a), and f ∗ is C 2
on every open subinterval of (−a, a) disjoint from {± 21 , ±(a − 12 )}.
Proof. Step 1: Symmetrization and uniform bounds. For any nonzero f ∈ L1 (R) ∩ L2 (R),
replacing f by |f | leaves ∥f ∥1 ∥f ∥2 unchanged and cannot decrease ⟨f, Kf ⟩. Letting |f |# denote
the symmetric decreasing rearrangement of |f |, equimeasurability preserves ∥f ∥1 and ∥f ∥2 , while
Riesz’s rearrangement inequality [6, Theorem 3.7] yields ⟨|f |, K|f |⟩ ≤ ⟨|f |# , K|f |# ⟩ because
1[−1/2,1/2] is symmetric decreasing. Thus C3∗ = sup{J (f ) : f ≥ 0 symmetric decreasing, ∥f ∥1 =
1}.
Take a maximizing sequence (fn ) of symmetric decreasing functions with ∥fn ∥1 = 1 and
Rn := ∥fn ∥2 . By Lemma 2.1, J (fn ) ≥ 45 for all sufficiently large n. On the other hand, ∥Kfn ∥2 ≤
∥1[−1/2,1/2] ∥1 ∥fn ∥2 = Rn gives ⟨fn , Kfn ⟩ ≤ Rn2 , so J (fn ) ≤ Rn ; and ∥Kfn ∥∞ ≤ ∥fn ∥1 = 1 gives
⟨fn , Kfn ⟩ ≤ 1, so J (fn ) ≤ 1/Rn . Hence
4
5
≤ Rn ≤
5
4

for all large n.

(11)

Because fn is nonnegative, even, and nonincreasing with ∥fn ∥1 = 1, for every x =
̸ 0 we have
R |x|
1
2|x|fn (x) ≤ −|x| fn (y) dy ≤ 1, i.e., 0 ≤ fn (x) ≤ 2|x| .
Step 2: Compactness via Helly’s theorem. On each interval [1/m, m], the monotone functions
(fn ) are uniformly bounded by m/2. By Helly’s selection theorem and a diagonal extraction, a
subsequence (still denoted fn ) converges pointwise on R \ {0} to an even nonincreasing function
f ∗ : R \ {0} → [0, ∞) (setting f ∗ (0) := limx→0+ f ∗ (x) ∈ [0, ∞] until Step 3 shows f ∗ ∈ L∞ ).
By Fatou’s lemma, ∥f ∗ ∥1 ≤ 1 and ∥f ∗ ∥2 ≤ lim inf n→∞ Rn . To show ⟨fn , Kfn ⟩ → ⟨f ∗ , Kf ∗ ⟩, fix
ε > 0. By Cauchy–Schwarz and (11), for every η > 0,
Z
|x|<η

fn (x) (Kfn )(x) dx ≤

Z
|x|<η

fn (x) dx ≤

p

2η Rn ≤

5p
2η,
4

1
uniformly in n. Likewise, for every M > 0, using fn (x) ≤ 2M
for |x| > M and
∥fn ∥1 = 1,
Z
1
fn (x) (Kfn )(x) dx ≤
,
2M
|x|>M

R (Kfn )(x) dx =

R

uniformly in n. Choosing η small and M large makes both tails (for fn and f ∗ ) less than ε/3. On
1
the compact annulus η ≤ |x| ≤ M , we have 0 ≤ fn (x) ≤ 2η
uniformly and (Kfn )(x) → (Kf ∗ )(x)
5


√
R
pointwise by Vitali convergence on [x − 12 , x + 12 ] (splitting into |y| < δ, where |y|<δ fn ≤ 54 2δ
1
uniformly, and |y| ≥ δ, where 0 ≤ fn ≤ 2δ
uniformly and bounded convergence applies). Bounded
convergence on η ≤ |x| ≤ M then yields limn→∞ ⟨fn , Kfn ⟩ = ⟨f ∗ , Kf ∗ ⟩. Since ⟨f ∗ , Kf ∗ ⟩ =
lim J (fn )Rn ≥ ( 45 )2 > 0, we have f ∗ ̸≡ 0, and Fatou’s lemma gives
⟨fn , Kfn ⟩
⟨f ∗ , Kf ∗ ⟩
≤
= J (f ∗ ) ≤ C3∗ .
n→∞ ∥fn ∥1 ∥fn ∥2
∥f ∗ ∥1 ∥f ∗ ∥2

C3∗ = lim

Equality holds throughout this chain; because ⟨fn , Kfn ⟩ → ⟨f ∗ , Kf ∗ ⟩ > 0, ∥f ∗ ∥1 ≤ 1 = ∥fn ∥1 ,
and ∥f ∗ ∥2 ≤ lim inf n→∞ Rn , strict inequality in either Fatou bound would contradict J (f ∗ ) ≤ C3∗ .
Thus ∥f ∗ ∥1 = 1, ∥f ∗ ∥2 = limn→∞ Rn , and f ∗ is a global maximizer over L1 (R) ∩ L2 (R) \ {0}.
Step 3: Unconstrained Euler–Lagrange equation and regularity. Because a symmetric decreasing global maximizer f ∗ maximizes J over all nonnegative f ∈ L1 (R) ∩ L2 (R) (not merely
symmetric decreasing ones), for any bounded compactly supported η ∈ L1 ∩ L2 such that
f ∗ + εη ≥ 0 for small ε > 0, differentiating J (f ∗ + εη) at ε = 0 gives
⟨f ∗ + εη, K(f ∗ + εη)⟩
2
C ∗ CR
d
=
Kf ∗ −
0 ≥
f −
, η .
dε ε=0 ∥f ∗ + εη∥1 ∥f ∗ + εη∥2
R
2R
2


d
Here we used ∥f ∗ ∥1 = 1, ⟨f ∗ , Kf ∗ ⟩ = CR, and the identity dε
∥f ∗ + εη∥1 |ε=0 = η (valid since
f ∗ + εη ≥ 0). Taking ±η supported on {f ∗ > τ } for every τ > 0 yields Kf ∗ = λf ∗ + µ a.e. on
{f ∗ > 0}, while taking arbitrary η ≥ 0 on {f ∗ = 0} yields Kf ∗ ≤ µ a.e. on {f ∗ = 0}.
Since f ∗ ∈ L1 (R), the convolution Kf ∗ = f ∗ ∗ 1[−1/2,1/2] is continuous, even, nonincreasing on
[0, ∞), and satisfies lim|x|→∞ (Kf ∗ )(x) = 0. Redefining f ∗ on a null set by (9) preserves symmetry,
monotonicity, and J (f ∗ ), and makes f ∗ continuous everywhere. Because µ = CR/2 > 0 and
(Kf ∗ )(x) → 0 as |x| → ∞, the open set {x : f ∗ (x) > 0} = {x : (Kf ∗ )(x) > µ} is a bounded
symmetric open interval (−a, a) with f ∗ (±a) = 0 and (Kf ∗ )(±a) = µ. Finally, continuity of
f ∗ implies Kf ∗ ∈ C 1 (R) with (Kf ∗ )′ (x) = f ∗ (x + 12 ) − f ∗ (x − 21 ), so f ∗ ∈ C 1 (−a, a) satisfies
λ(f ∗ )′ (x) = f ∗ (x + 12 ) − f ∗ (x − 12 ). Differentiating once more gives C 2 regularity away from the
boundary jumps of (f ∗ )′ at ±a shifted by ± 12 .

R

3

Exact Support Localization: 12 < a < 34

Throughout Sections 3 and 4, let f ∗ be any continuous symmetric decreasing global maximizer
of J normalized to I1 := ∥f ∗ ∥1 = 1 (or equivalently, rescaled by f ∗ (0) = 1 when convenient,
keeping I1 := ∥f ∗ ∥1 , I2 := ∥f ∗ ∥22 , and the homogeneous balance relation λI2 = µI1 , where
f ∗ (x) = λ1 ((Kf ∗ )(x) − µ)+ on R). Let [−a, a] be its support, and set C := J (f ∗ ) = C3∗ . By
Lemma 2.1, C > 45 .
Proposition 3.1 (Regime I Exclusion: a > 14 ). No global maximizer satisfies a ≤ 41 .
Proof. If a ≤ 14 , then |x − y| ≤ 2a ≤ 12 for all x, y ∈ [−a, a], so (Kf ∗ )(x) = I1 identically on
√
∗ is constant on [−a, a], whence I = I 2 /(2a) and J (f ∗ ) = I 2 /(I · I / 2a) =
[−a,
a].
By
(9),
f
2
1
1
1
1
√
2a ≤ √12 < 45 < C, a contradiction.
Proposition 3.2 (Regime II Exclusion: a > 21 ). No global maximizer satisfies 14 < a ≤ 12 .
Proof. Suppose 14 < a ≤ 21 , and rescale so that f ∗ (0) = 1. Set γ := 12 −a ∈ [0, 14 ), s := a− 14 ∈ (0, 14 ],
and ω := 1/λ > 0.
• For x ∈ [0, γ], we have x + 12 ≥ 12 ≥ a and x − 12 ≤ −a, so (Kf ∗ )(x) = I1 is constant; hence
f ∗ (x) ≡ 1 on [0, γ].
• For x ∈ (γ, a), we have x + 12 > a (so f ∗ (x + 12 ) = 0) and x − 12 = −( 12 − x) ∈ (−a, −γ). By
evenness, λ(f ∗ )′ (x) = −f ∗ ( 12 − x).
6


Setting u = x − 14 ∈ (−s, s) and decomposing f ∗ ( 14 + u) = E(u) + O(u) into even and odd
parts gives λE ′ (u) = O(u) and λO′ (u) = −E(u). Thus E ′′ + ω 2 E = 0 with E ′ (0) = 0, giving
E(u) = A cos(ωu) and O(u) = −A sin(ωu), so
∗

f (x) =

h

A cos ω(x − 41 )


i

√

=

− sin ω(x − 14 )


2 A cos

π
ω(x − 41 ) +
4


x ∈ [γ, a].

,

Since f ∗ > 0 on [γ, a) and f ∗ (a) = 0, the angle ω(x − 14 ) + π4 starts at π4 − ωs > − π2 and first hits
√
π
π
4s
∗
2 A,
2 at x = a, forcing ωs = 4 , i.e., λ = π . Continuity at x = γ (u = −s) yields 1 = f (γ) =
so A = √12 .
Evaluating the exact integrals on [0, a] = [0, γ] ∪ [γ, a] yields:
√
Z s
Z a
1
2 sin(π/4)
∗
√ cos(ωu) du =
f (x) dx =
= λ,
ω
2
−s
γ
Z s
Z a

1
f ∗ (x)2 dx =
1 − sin(2ωu) du = s,
−s 2
γ
so I2 = 2(γ + s) = 12 identically, I1 = 2(γ + λ) = 12 + 2s( π4 − 1), and µ = (Kf ∗ )(a) =
2γ + λ = 12 − 2s(1 − π2 ). Since 0 < s ≤ 14 and 2 < π < 4:
2s
1
λI2 =
≤
,
π
2π

1 1
2
µ ≥ −
1−
2 2
π


1
= ,
π

1
4
I1 = + 2s
−1
2
π


>

Ra

−γ f

∗ =

1
.
2

1
≥ λI2 , contradicting the stationarity condition λI2 = µI1 of (10).
Therefore µI1 > 2π

To exclude a ≥ 43 , we first prove an elementary sharp L2 -vs-L1 convexity inequality on the
outer wing [ 12 , a].
Lemma 3.3 (Choquet–Favard Convexity Inequality). Let δ > 0 and let g : [0, δ] → [0, ∞) be
continuous, nonincreasing, and convex with g(δ) = 0. Then
4
g(t) dt ≥
3δ
0

Z δ

2

Z δ
0

!2

Z δ

g(t) dt

and
0

g(t) dt ≤

δ
g(0).
2

(12)

Proof. The second inequality follows immediately from the secant bound g(t) ≤ g(0)(1 − t/δ)
on [0, δ]. For the first, since g is continuous, convex, and nonincreasing on [0, δ] with g(δ) = 0,
′ is nondecreasing and nonpositive on (0, δ) (possibly with g ′ (0+ ) = −∞).
its right derivative g+
+
Thus there exists a nonnegative σ-finite Borel measure ρ on (0, δ]—namely the distributional
′ on (0, δ) plus the boundary atom (−g ′ (δ)) δ at δ—with finite first moment
derivative dg+
δ
−
R
R
Rδ
τ2
(0,δ] τ dρ(τ ) = g(0) < ∞ (and hence finite second moment (0,δ] 2 dρ(τ ) = 0 g(t) dt < ∞) such
that
Z
Z
g(t) =

δ

t

(τ − t) dρ(τ ) =

(0,δ]

(τ − t)+ dρ(τ ),

t ∈ [0, δ].

′ (0+ ) = −f ∗ (0)/λ > −∞, so ρ is in fact finite in our application.) By
(In Proposition 3.4 below, g+
R
Tonelli’s theorem for nonnegative measurable functions on σ-finite measure spaces, 0δ g(t) dt =
R
τ2
(0,δ] 2 dρ(τ ), while

Z δ
0

g(t)2 dt =

ZZ
(0,δ]2

Kcf (τ, σ) dρ(τ ) dρ(σ),

where for u := min(τ, σ) and v := max(τ, σ) (0 < u ≤ v ≤ δ),
Kcf (τ, σ) :=

Z u
0

(u − t)(v − t) dt =

7

u2 (3v − u)
.
6


2

2

2 2

4
Comparing Kcf (τ, σ) pointwise against 3δ
· τ2 · σ2 = u3δv gives


u2 v 2
u2 
u2 
=
δ(3v − u) − 2v 2 =
2v(δ − v) + δ(v − u) ≥ 0
3δ
6δ
6δ
2
for every (τ, σ) ∈ (0, δ] . Integrating against dρ(τ ) dρ(σ) yields (12).

Kcf (τ, σ) −

Proposition 3.4 (Regime IV Exclusion: a < 34 ). Every symmetric decreasing global maximizer
satisfies a < 34 .
Proof. Normalize to I1 = ∥f ∗ ∥1 = 1, so 0a f ∗ = 12 , R = ∥f ∗ ∥2 , and µ = CR
2 . We already know
1
4
a > 2 by Propositions 3.1–3.2 and C > 5 by Lemma 2.1.
5
1
∗
Step 1: Elementary bound a ≤ 25
32 < 6 . Because f is nonincreasing on [0, a] and a > 2 , its
average over the rightmost interval [a − 21 , a] of length 12 is at most its average over [0, a]:
R

µ = (Kf ∗ )(a) =

Z a
a−1/2

f ∗ (y) dy ≤

1/2
a

Z a
0

f ∗ (y) dy =

1
.
4a

On the other hand, Cauchy–Schwarz on [−a, a] yields R = ∥f ∗ ∥2 ≥ √12a . Combining these with
µ = CR
2 gives

1
25
C
CR
1
1
5
√
<
=
≤
=µ ≤
=⇒ a ≤
< .
2
2
2
4a
2C
2(4/5)
32
6
2 2a
Step 2: Convexity on [ 12 , a] and SOS contradiction. Assume for contradiction that a ≥ 34 .
9
Setting δ := a − 12 , Step 1 gives δ ∈ [ 14 , 32
] ⊂ [ 14 , 13 ], and in particular a < 1. Therefore, for every
x ∈ ( 21 , a), we have x + 12 > 1 > a (so f ∗ (x + 21 ) = 0) and x − 12 ∈ (0, δ), so Theorem 2.2 yields
λ(f ∗ )′ (x) = −f ∗ (x − 12 ),

x ∈ ( 12 , a).

Since f ∗ is nonincreasing on [0, δ], its derivative (f ∗ )′ is nondecreasing on ( 12 , a); hence f ∗ is
convex on [ 21 , a] with f ∗ (a) = 0.
Partition [0, a] into [0, δ], [δ, 21 ], and [ 12 , a] (of lengths δ, 12 − δ, and δ respectively) and define
the nonnegative masses
M1 :=
Notice that µ =

Ra

a−1/2 f

Z δ

∗

M2 :=

f ,
0

∗ =M

Z 1/2

∗

f ,
δ

M3 :=

2 + M3 > 0. By monotonicity of f

M1 ≥

δ

M2
1
2 −δ

Z a

f ∗.

1/2

∗ on [0, 1 ] and δ ≥ 1 ≥ 1 − δ,
2
4
2

≥ M2 ,

while by Lemma 3.3 applied to g(t) = f ∗ ( 12 + t) on [0, δ] and f ∗ ≥ f ∗ ( 12 ) on [0, δ],
M1 ≥ δ f ∗ ( 12 ) ≥ 2M3 .
Averaging these two lower bounds gives M1 ≥ 12 M2 + M3 . Now apply Cauchy–Schwarz on [0, δ]
and [δ, 21 ], and Lemma 3.3 on [ 21 , a]:
2µ2
R2
=
=
C2
2

Z a
0

(f ∗ )2 ≥

M12
M2
4M32
+ 1 2 +
.
δ
3δ
2 −δ

1
Because δ ∈ [ 14 , 31 ] implies 1δ ≥ 3 and 1 −δ
≥ 4, while C > 45 implies C22 < 25
8 , we obtain
2

25
(M2 + M3 )2
2
8
3
25
≥ (M2 + 2M3 )2 + 4M22 + 4M32 − (M2 + M3 )2
4
8
13
9
=
(M2 − M3 )2 + M32 > 0,
8
4
since (M2 , M3 ) ̸= (0, 0) (as M2 + M3 = µ > 0). This contradiction forces a < 43 .
0 =

R2

−

2µ2
C2

> 3M12 + 4M22 + 4M32 −

8


4

Exact Coupled Three-Region Delay-Differential Solution

By Section 3, every symmetric decreasing global maximizer f ∗ has support [−a, a] with a = 12 + δ
and δ ∈ (0, 14 ). Rescale f ∗ so that f ∗ (0) = 1, and set ω := 1/λ > 0.
Theorem 4.1 (Exact Algebraic Parametrization of Regime III Solutions). Let f ∗ : R → [0, ∞)
be any continuous, even, nonincreasing function supported on [−a, a] with a = 12 + δ, δ ∈ (0, 14 ),
f ∗ (0) = 1, f ∗ > 0 on (−a, a), f ∗ (±a) = 0, satisfying λf ∗ (x)√+ µ = (Kf ∗ )(x) on [−a, a] for
some λ, µ > 0. Then there exists a unique parameter t ∈ q
(0, 1/ 2) such that, with ϕ := arctan t,
√
ϕ
π
1+2t2
t
√
θ := 4 − arctan( 2 t), ω = ω(t) as in (5), δ = 2 ω , A = 2(1+t
, f ∗ is given
2 ) , and c = √
2
2(1+t )

identically by (7) (with t in place of t∗ ). Furthermore, its exact norms and threshold are
I1 =

2 Q(t)
√
,
ω 1 + t2

I2 = A2 =

1 + 2t2
,
2(1 + t2 )

µ=

P (t)
√
,
ω 1 + t2

(13)

and the stationarity condition λI2 = µI1 holds if and only if G(t) = 0.
Proof. Since 0 < δ < 14 , the four open intervals (0, δ), (δ, 12 − δ), ( 12 − δ, 21 ), and ( 12 , 12 + δ) partition
(0, a) cleanly.
Step 1: Coupled core-and-wing system on [0, δ]. Define u(s) := f ∗ (s), v(s) := f ∗ ( 12 − s),
and w(s) := f ∗ ( 12 + s) for s ∈ [0, δ]. For s ∈ (0, δ), we have 1 − s > 34 > a and 1 + s > a, so
f ∗ (1 ± s) = 0. Using λ(f ∗ )′ (x) = f ∗ (x + 12 ) − f ∗ (x − 12 ) and evenness of f ∗ :
λu′ (s) = w(s) − v(s),

λv ′ (s) = u(s),

λw′ (s) = −u(s),

s ∈ (0, δ).

(14)

Continuity at s = 0 gives u(0) = 1 and v(0) = w(0) =: c = f ∗ ( 12 ), whence λu′ (0+ ) = w(0) − v(0) =
0. Adding the last two equations in (14) yields the conserved sum v(s) + w(s) ≡ 2c, while
subtracting them yields λ(w − v)′ = −2u, so u′′ (s) + 2ω 2 u(s) = 0 on (0, δ) with u(0) = 1,
u′ (0+ ) = 0. By uniqueness of linear ODEs,
√
1
v(s) = c + √ sin( 2 ωs),
2

√
u(s) = cos( 2 ωs),
Set ϕ :=

√
1
w(s) = c − √ sin( 2 ωs).
2

√

2 ωδ > 0. The boundary condition 0 = f ∗ (a) = w(δ) uniquely fixes c = √12 sin ϕ. Since
√
u(s) = cos( 2 ωs) > 0 on [0, δ] (as δ < a), we must have 0 < ϕ < π2 .
Step 2: Middle plateau [δ, 21 −δ]. For x ∈ (δ, 12 −δ), we have x+ 12 ∈ (a, 1−δ) (so f ∗ (x+ 12 ) = 0)
and 12 − x ∈ (δ, 21 − δ), so λ(f ∗ )′ (x) = −f ∗ ( 12 − x). Exactly as in Proposition 3.2, decomposing
around x = 14 yields
f

∗

h

(x) = A cos ω(x − 14 )


i

− sin ω(x − 41 )

=

√


2 A cos

π
ω(x − 41 ) +
4


,

x ∈ [δ, 12 − δ].

Set θ := ω( 14 − δ) > 0. Since f ∗ (x) > 0 for all x ∈ [δ, 21 − δ], evaluating at x = 14 gives A > 0, and
positivity up to x = 12 − δ forces θ + π4 < π2 , i.e., 0 < θ < π4 .
Step 3: Continuity matching and single-parameter collapse. Continuity of f ∗ at x = δ and
x = 21 − δ reads
√
A(cos θ + sin θ) = u(δ) = cos ϕ,
A(cos θ − sin θ) = v(δ) = 2 sin ϕ.
Dividing the second equation by the first eliminates A and yields
tan


cos θ − sin θ √
π
−θ =
= 2 tan ϕ.
4
cos θ + sin θ


√
√
Setting t := tan ϕ > 0, the constraint 0 < θ < π4 is equivalent to 0 < 2 t < 1, i.e., t ∈ (0, 1/ 2),
√
and determines θ = π4 − arctan( 2 t) explicitly. Moreover, ω4 = θ + √ϕ2 yields ω = ω(t) =
9


√
√
π − 4 arctan( 2 t) + 2 2 arctan t and δ = √ϕ2 ω . Since cos ϕ = (1 + t2 )−1/2 , sin ϕ = t(1 + t2 )−1/2 ,
√
√
√
p
cos θ + sin θ = 2 cos( π4 − θ) = 2(1 + 2t2 )−1/2 , and sin θ = (1 − 2 t)/ 2(1 + 2t2 ), we obtain
the pure algebraic formulas
cos ϕ
=
A=
cos θ + sin θ

s

1 + 2t2
,
2(1 + t2 )

sin ϕ
t
c= √ = p
.
2(1 + t2 )
2

Step 4: Exact integration and cancellation of δ in I2 . Integrating over the four subintervals of
[0, a]:
t
sin ϕ
=√ √
,
u= √
2
ω
2 ω 1 + t2
0
√
Z 1/2−δ
2A sin θ
1 − 2t
∗
f =
= √
,
ω
ω 1 + t2
δ
Z δ

Z a

∗

1/2−δ

f =

Z δ
0

(v + w) = 2cδ =

tϕ
√
.
ω 1 + t2

√

√

Q(t)
P (t)
√ 2+tϕ = √
√2 t+tϕ = √
Summing gives 12 I1 = 1−t/
and µ = (Kf ∗ )(a) = δa f ∗ = 1−
.
ω 1+t2
ω 1+t2
ω 1+t2
ω 1+t2
Furthermore,
verifying
the
integral
equation
at
x
=
0
confirms
zero
residual
identically
for
every
√
R
ϕ
t ∈ (0, 1/ 2): since 0δ v(s) ds = cδ + 1−cos
2ω , we have

R

1/2−δ
1
v − −
f +
f ∗ + 2cδ
u+
(Kf )(0) − λ − µ = 2
ω
0
δ
δ
0
√
√
2 sin ϕ + (cos ϕ − 2 sin ϕ) + (1 − cos ϕ) − 1
=
= 0.
ω

Z δ

∗

Z 1/2−δ

∗

Z δ !

Z

!

√
Hence the integrated equation λf ∗ + µ = Kf ∗ holds everywhere on [−a, a] for every t ∈ (0, 1/ 2)
(and (Kf ∗ )(x) < µ for |x| > a because Kf ∗ is strictly decreasing on [a, a + 12 ] and identically
0 < µ on [a + 12 , ∞)).
√
For the L2 norm, setting k := 2 ω so kδ = ϕ:
Z δ
0

Z a

∗ 2

1/2−δ

Z 1/2−δ
δ

u2 =

(f ) =

δ sin(2ϕ)
+
,
2
4k
Z δ
0

(f ∗ )2 = A2

(v + w ) =


2

2

Z δ
0

2c2 + sin2 (ks) ds = 2c2 δ +


δ sin(2ϕ)
−
,
2
4k

1
− 2δ .
2


2

t
Remarkably, not only does sin(2ϕ)
cancel between u2 and v 2 + w2 , but also 1 + 2c2 = 1 + 1+t
2 =
4k
1+2t2
= 2A2 , so all δ-terms cancel completely:
1+t2


I2 = 2 δ(1 + 2c2 ) + A2


1
2 − 2δ


= 2 2A2 δ + 21 A2 − 2A2 δ


= A2 =

1 + 2t2
.
2(1 + t2 )

Finally, multiplying λI2 − µI1 by 2ω 2 (1 + t2 ) > 0 yields
2ω 2 (1 + t2 )(λI2 − µI1 ) = ω(t)(1 + 2t2 ) − 4 P (t) Q(t) = G(t),
so λI2 = µI1 ⇐⇒ G(t) = 0. At any root t∗ of G(t) = 0, we have ⟨f ∗ , Kf ∗ ⟩ = λI2 + µI1 = 2λI2 ,
and hence
p
√
2λI2
2 I2
2(1 + 2(t∗ )2 )
∗
J (f ) = √ =
=
.
ωI1
2 Q(t∗ )
I1 I2
10


5

Global Strict Monotonicity, Uniqueness, and Discrete Corollary

Proposition
5.1 (Global Strict Monotonicity and Unique Root
√
√ of G(t)). The function G :
[0, 1/ 2] → R defined in (4) satisfies G(0) = π − 4 < 0, G(1/ 2) > 23 > 0, and G′ (t) > 25 > 0
√
√
for every t ∈ [0, 1/ 2]. Consequently, G(t) = 0 has a unique root t∗ ∈ (0, 1/ 2).
Proof. Differentiating (5) yields the cancellation
√
√
√
4 2
2 2
2 2
′
ω (t) = −
+
= −
,
1 + 2t2 1 + t2
(1 + 2t2 )(1 + t2 )
√

2 2
d
t
ω(t)(1 + 2t2 ) = 4t ω(t) − 1+t
so dt
Meanwhile, setting h(t) := arctan t + 1+t
2.
2 , we have
√
1
′
′
√
P (t) = h(t) − 2 and Q (t) = h(t) − 2 , and therefore


√

2 2
′
′
G (t) = 4t ω(t) −
−
4
P
(t)
Q(t)
+
P
(t)
Q
(t)
.
1 + t2
′

(15)

Using P (t) = Q(t) − √t2 and P ′ (t) = Q′ (t) − √12 yields P ′ Q + P Q′ = − √Q2 + (P + Q)Q′ , which
√
cancels the leading 2 2 term near t = 0 and rewrites (15) identically as
√ 
G (t) = 4t ω(t) + 2 2 Q(t) −
′

1
1 + t2


− 4 P (t) + Q(t) Q′ (t).

(16)


Endpoint signs. Clearly G(0) = π − 4 < 0. For t ≥ 0, differentiating r(t) := arctan t − 1+tt2 /3
√
4t4
t
gives r′ (t) = 9(1+t2 )(1+t
2, this yields
2 /3)2 ≥ 0 with r(0) = 0, so arctan t ≥ 1+t2 /3 . At t = 1/
√
√
3 2
1
3
α := arctan(1/ 2) ≥ 7 > 0.606 > 5 , while the alternating Taylor bound gives α < √12 − 6√
+
2
√
√
√
√
1√
α
√ < 0.625 = 5 . Since ω(1/ 2) = 2 2 α, P (1/ 2) = √
= 6053
, and Q(1/ 2) = 12 + √α2 , we
8
20 2
2
2
obtain


√
√
√

3
1
3
G(1/ 2) = 4 2 α − 2α √ + α = α 3 2 − 2α > (4.24 − 1.25) = 1.794 > .
5
2
2
√
Uniform elementary bounds on [0, 1/ 2]. Since h′ (t) = (1+t2 2 )2 > 0, h increases strictly
√
√
√
from h(0) = 0 to h(1/ 2) = α + 32 < 0.625 + 0.472 = 1.097 < 1.10 < 2. Hence P ′ (t) =
√
√
h(t) −
from
P (0) = 1 to
√ 2 <α−0.31 < 0 everywhere on′ [0, 1/ 2], so P decreases strictly
√
√
√
P (1/ 2) = 2 > 0.428 > 0. Likewise ω (t) < 0 implies ω(t) ≥ ω(1/ 2) = 2 2 α > 1.714. For
2

2

2(1−t )
Q, using arctan t ≥ 1+tt2 /3 gives Q(t) ≥ q(t) := 1 − √t2 + 1+tt 2 /3 . Since q ′′ (t) = (1+t
2 /3)3 > 0 on
√
√
[0, 1/ 2], q is strictly convex; evaluating its tangent line at t = 25 gives q( 25 ) = 1 − 52 + 12
>
√ 79
2
1
4500
′
√
1 − 0.283 + 0.151 = 0.868 and 0 < q ( 5 ) = − 2 + 6241 < 0.014, whence for all t ∈ [0, 1/ 2],

Q(t) ≥ q(t) ≥ q( 25 ) + q ′ ( 25 )(t − 25 ) > 0.868 − 0.014(0.4) = 0.8624 > 0.86.
√
Four-subinterval proof of G′ (t) > 25 . We partition [0, 1/ 2] into four elementary subintervals
and verify a wide positive margin on each:
6
• On [0, 16 ] (using (16)): h(t) ≤ h( 16 ) < 16 + 37
< 0.330, so −Q′ (t) > 0.707 − 0.330 = 0.377.
√

1
1
> 0.882, P (t) ≥ 1 − 62 > 0.764, Q(t) − 1+t
Moreover Q(t) ≥ 1 − 6√
2 > 0.882 − 1 = −0.118,
2
and 4tω(t) ≥ 0, giving
√
G′ (t) > 2 2(−0.118) + 4(0.764 + 0.882)(0.377) > −0.334 + 2.482 = 2.148 > 2.

11


√
Figure 2: (a) The transcendental balance function G(t) on [0, 1/ 2], strictly increasing with
numerical minimum min G′ (t) ≈ 3.3223 (and 128-slice exact-Q certified lower bound G′ (t) ≥
3.2288 > 3) and unique root t∗ ≈ 0.17854. (b) Complete support-radius phase diagram covering
all four regimes: Regime I (a ≤ 41 ), Regime II ( 14 < a ≤ 12 ), Regime III ( 12 < a < 34 , containing the
exact extremizer at a∗ ≈ 0.54711), and Regime IV (a ≥ 34 , excluded by SOS), compared against
the standing bounds of Barnard–Steinerberger (2020) and Madrid–Ramos (2021).
3
′
= 19
• On [ 16 , 13 ] (using (16)): h(t) ≤ h( 13 ) < 13 + 10
30 < 0.634, so −Q (t) > 0.707−0.634 = 0.073.
2
1
36
Since 4tω(t) ≥ 3 (1.714) > 1.142, Q(t) − 1+t2 > 0.862 − 37 > −0.111, and P (t) ≥ P ( 13 ) >
1 − 0.472 + 0.107 = 0.635,
√
G′ (t) > 1.142 + 2 2(−0.111) + 4(0.635 + 0.862)(0.073)

> 1.142 − 0.314 + 0.437 = 1.265 > 1.
√

√

2 2
2 2
′
• On [ 13 , 21 ] (using (15)): 4tω(t) ≥ 43 (1.714) > 2.285, − 1+t
2 ≥ − 10/9 > −2.546, −4P (t)Q(t) >
4(0.31)(0.862) > 1.068, P (t) ≤ P ( 13 ) < 0.636, and Q′ (t) ≤ h( 12 ) − √12 < 0.464 + 0.400 −
0.707 = 0.157, whence

G′ (t) > 2.285 − 2.546 + 1.068 − 4(0.636)(0.157) > 0.407 >

2
.
5

√
√
√
2 2
2 2
• On [ 12 , 1/ 2] (using (15)): we have 4tω(t) ≥ 2(1.714) = 3.428, − 1+t
2 ≥ − 5/4 > −2.263,
√
−4P ′ (t)Q(t) > 1.068, P (t) ≤ P ( 12 ) < 1 − 0.707 + 0.232 = 0.525, and Q′ (t) ≤ h(1/ 2) −
√
1/ 2 < 1.10 − 0.707 = 0.393, whence

G′ (t) > 3.428 − 2.263 + 1.068 − 4(0.525)(0.393) > 1.407 > 1.
√
√
Thus G′ (t) > 25 > 0 on all of [0, 1/ 2], so G(t) = 0 has a unique root t∗ ∈ (0, 1/ 2).
Remark 5.2 (Sharper Exact-Rational Monotonicity Certificate). The analytic proof of √
Proposi7072
tion 5.1 requires no computer assistance. Independently, partitioning [0, 10000
] ⊃ [0, 1/ 2] into
128 uniform rational subintervals and evaluating (15) in AST-pure rational interval arithmetic
(Certificate C05 in scripts/verify_zero_float.py)
certifies the sharper uniform lower bound
√
G′ (t) ≥ 3.2288601665 > 3 on [0, 1/ 2], close to the true numerical minimum mint∈[0,1/√2] G′ (t) ≈
3.32232 attained near t ≈ 0.47942.

12


Proof of Theorem 1.1. By Theorem 2.2, a symmetric decreasing global maximizer f ∗ exists and
satisfies (9)–(10) on its support [−a, a]. By Propositions 3.1, 3.2, and 3.4, necessarily 12 < a < 34 .
∗
By Theorem
the one-parameter family indexed by
√ 4.1, up to positive scaling, f belongs to
∗
t ∈ (0, 1/ 2) with G(t) = 0. By Proposition 5.1, t = t is unique, and therefore C3∗ = J (f ∗ ) is
given by (3) with f ∗ as in (7).
Proof of Theorem 1.2. Let f ∈ L1 (R) ∩ L2 (R) \ {0} satisfy J (f ) = C3∗ . Then g := |f | and its
symmetric decreasing rearrangement g # both satisfy J (g) = J (g # ) = C3∗ , with
⟨f, Kf ⟩ = ⟨g, Kg⟩ = ⟨g # , Kg # ⟩.
By Theorem 1.1 and Proposition 5.1, there exists β > 0 such that g # = βf ∗ a.e.; without loss of
generality rescale so β = 1, i.e., g # = f ∗ a.e. Note that f ∗ is continuous and strictly decreasing
on [0, a∗ ] with 2a∗ > 1 (since a∗ = 0.5471075 . . . > 12 ).
Step 1: Uniqueness of |f | up to translation via Burchard’s theorem.
Since g # = f ∗ ≤ 1 a.e.,
R1
we have 0 ≤ g ≤ 1 a.e., and the layer-cake representation g(x) = 0 1Er (x) dr holds for a.e. x ∈ R,
where Er := {x ∈ R : g(x) > r} has measure |Er | = |{f ∗ > r}| ∈ (0, 2a∗ ) for every r ∈ (0, 1). By
Fubini’s theorem,
⟨g, Kg⟩ =

Z 1Z 1
0

0

⟨1Es , K1Er ⟩ ds dr ≤

Z 1Z 1
0

0

⟨1E # , K1E # ⟩ ds dr = ⟨f ∗ , Kf ∗ ⟩.
s

r

Equality forces ⟨1Es , K1Er ⟩ = ⟨1E # , K1E # ⟩ for almost every (s, r) ∈ (0, 1)2 . By Fubini’s
s
r
theorem, there exists a full-measure subset R0 ⊂ (0, 1) such that for every r ∈ R0 , the slice
Sr := {s ∈ (0, 1) : ⟨1Es , K1Er ⟩ = ⟨1E # , K1E # ⟩} has full measure in (0, 1).
s
r
Because f ∗ is continuous and strictly decreasing on [0, a∗ ] with 2a∗ > 1 (and 2a∗ < 2), the
map s 7→ |Es | maps (0, 1) continuously onto (0, 2a∗ ). For any r ∈ R0 , let ℓ2 := |Er | ∈ (0, 2a∗ ) and
consider the nonempty open set
Ur :=

s ∈ (0, 1) : 1 < |Es | < min(2a∗ , 1 + ℓ2 ) .


For every s ∈ Ur ∩ Sr (a positive-measure set), setting ℓ1 := |Es |, the three lengths (ℓ1 , ℓ2 , 1)
satisfy all three strict triangle inequalities:
ℓ1 + ℓ2 > 1,

ℓ1 + 1 > ℓ2

(since ℓ1 + 1 > 2 > 2a∗ ≥ ℓ2 ),

ℓ2 + 1 > ℓ1 .

Since the kernel interval [− 12 , 21 ] is centered at 0, Burchard’s characterization of equality in the
one-dimensional three-set Riesz rearrangement inequality [2, Theorem 1] (see also [6, Theorem 3.9])
implies that Es and Er are both intervals (up to null sets) with centers x0 (s) and x0 (r) satisfying
x0 (s) − x0 (r) = 0, i.e., x0 (r) = x0 (s).
To show that x0 (r) is independent of r ∈ R0 , let r1 , r2 ∈ R0 be arbitrary. Because 2a∗ > 1
and |Er1 |, |Er2 | > 0, the open intersection
Ur1 ∩ Ur2 =


s ∈ (0, 1) : 1 < |Es | < min(2a∗ , 1 + |Er1 |, 1 + |Er2 |)

is nonempty and therefore has positive measure. Since Sr1 ∩ Sr2 has full measure in (0, 1), we may
pick a single s ∈ Ur1 ∩ Ur2 ∩ Sr1 ∩ Sr2 , for which Burchard’s theorem yields x0 (r1 ) = x0 (s) = x0 (r2 ).
Hence there is a single constant x0 ∈ R such that every superlevel set Er (r ∈ R0 ) agrees up to a
null set with (x0 − |Er |/2, x0 + |Er |/2), whence g(x) = f ∗ (x − x0 ) for a.e. x ∈ R.
Step 2: Constant sign. Translating so x0 = 0, we have |f | = f ∗ a.e. and
ZZ

f ∗ (x)f ∗ (y) − f (x)f (y) dx dy = 0.


|x−y|≤1/2

Since f ∗ (x)f ∗ (y) ≥ f (x)f (y) everywhere, we must have f (x)f (y) = f ∗ (x)f ∗ (y) > 0 for a.e.
(x, y) ∈ (−a∗ , a∗ )2 with |x − y| ≤ 12 . Partition (−a∗ , a∗ ) into P+ = {x ∈ (−a∗ , a∗ ) : f (x) > 0} and
13


Figure 3: (a) Asymptotic sharpness of the discrete inequality (8): sampled f ∗ weights converge
4
rapidly to C3∗ ≈ 0.80559, strictly exceeding the optimal interval-indicator limit 3√
≈ 0.76980.
3
∗
(b) Complete collapse of historical upper and lower bounds to the exact constant C3 .
P− = {x ∈ (−a∗ , a∗ ) : f (x) < 0}, and set I0 := (− 41 , 14 ). Since |x − y| ≤ 12 for all x, y ∈ I0 , we
have |(P+ ∩ I0 ) × (P− ∩ I0 )| = 0, so either |P+ ∩ I0 | = 0 or |P− ∩ I0 | = 0. Without loss of generality
|P− ∩ I0 | = 0, so f > 0 a.e. on I0 . Now for every x ∈ (−a∗ , a∗ ), the intersection (x − 12 , x + 12 ) ∩ I0
is a nonempty open interval because a∗ − 12 = δ ∗ < 14 ; hence |P− ∩ (−a∗ , a∗ )| = 0, proving f = f ∗
a.e. (or f = −f ∗ a.e. in the opposite case).
Proof of Theorem 1.3. (a) Window scaling. Given L > 0 and f ∈ L1 (R) ∩ L2 (R), define f˜(u) :=
f (2Lu). Then ∥f˜∥1 = (2L)−1 ∥f ∥1 , ∥f˜∥2 = (2L)−1/2 ∥f ∥2 , and substituting x = 2Lu, t = 2Ls
gives
Z L Z
−L R

Z 1/2 Z

f˜(u)f˜(u + s) du ds
√
≤ (2L)2 C3∗ ∥f˜∥1 ∥f˜∥2 = 2L C3∗ ∥f ∥1 ∥f ∥2 ,

f (x)f (x + t) dx dt = (2L)

2

−1/2 R

with equality characterization inherited directly from Theorem 1.2.
1
(b) Sharp discrete inequality. Fix an integer N ≥ 1, set h := 2N
, and associate to any
1
2
w ∈ ℓ (Z) ∩ ℓ (Z) the piecewise-constant function fw (x) := wk on Ik := [(k − 12 )h, (k + 12 )h)
√
(k ∈ Z). Then ∥fw ∥1 = h∥w∥1 and
∥f
∥
=
h ∥w∥2 . For any k, m ∈ Z with j := m − k, a direct
w
2
RR
evaluation of the overlap area Ik ×Im 1|x−y|≤N h dy dx gives:
• h2 when |j| < N (since |x − y| ≤ (|j| + 1)h ≤ N h on all of Ik × Im ),
• 12 h2 when |j| = N (the region {|x − y| ≤ N h} cuts Ik × Im exactly along its diagonal),
• 0 when |j| > N (since |x − y| ≥ (|j| − 1)h ≥ N h with strict inequality on the interior).
2
Summing over all (k, m) ∈ Z2 yields
√ ⟨fw , Kfw ⟩ = h SN (w). Applying Theorem 1.1 to fw ,
2
−1/2
dividing by h , and using h
= 2N gives (8). Taking w = 1A for a finite set A ⊂ Z yields
(N )
the finite-set corollary. Finally, sampling wk := f ∗ (k/(2N )) gives piecewise-constant Riemann
approximations fw(N ) → f ∗ in both L√1 (R) and L2 (R) as N → ∞ (since f ∗ is continuous and
compactly supported), so SN (w(N ) )/( 2N ∥w(N ) ∥1 ∥w(N ) ∥2 ) = J (fw(N ) ) → J (f ∗ ) = C3∗ .

14


6

Three-Layer Formal and Exact-Rational Verification

To eliminate any possibility of numerical drift, hidden circularity, or algebraic slips, all quantitative
claims and algebraic steps are independently verified across three complementary layers in the
public MIT companion repository:
https://github.com/lluiseriksson/barnard-steinerberger-l1-l2-sharp.
1. Layer 1 — AST-Pure Zero-Float Exact-Q Certification (verify_zero_float.py):
Uses exclusively Python int and fractions.Fraction (constructed via Fraction(p, q)),
with a self-audit (C10) verifying 0 float literals, 0 float() calls, 0 ast.Div nodes, 0
ast.Pow nodes, and 0 numeric imports (math, numpy, scipy, sympy, mpmath, decimal).
Exact Machin/Gregory–Leibniz alternating series and integer Newton
√ isqrt with outwardrounded integer scaling certify ten checks (C01–C10): 60-digit π and 2 enclosures (C01); the
exact parabola bootstrap J (g∩ )2 = 6627/10240 > 16/25 (C02); Regime I–II and Regime IV
SOS identities (C03–C04); global strict monotonicity√G′ (t) ≥ 3.2288601665 > 3 across 128
7072
contiguous rational slices covering [0, 10000
] ⊃ [0, 1/ 2] (C05); 50-digit rational root and
extremizer enclosures (C06–C07); integral-equation boundary consistency at x = 0 (C08);
discrete corollary checks (C09); and deterministic SHA-256 manifest digest (Appendix A,
C10).
2. Layer 2 — Constructive Init-Only Lean 4.36.0 Formalization: The standalone Lean
module BarnardSteinerbergerSharp.lean and axiom checker AuditAxioms.lean (in
lean/) compile cleanly under lean -DwarningAsError=true with zero Mathlib dependencies and zero forbidden axioms (0 sorry, 0 Classical.choice, 0 Lean.ofReduceBool).
They mechanize 55 constructive theorems covering the algebraic, convexity-kernel, SOS,
delay-ODE cancellation, triangle-inequality arithmetic, and certificate-comparison backbone
(Sections 3–5). Note explicitly what is not formalized in Lean 4: the analytic functionalanalysis steps (Helly selection, Riesz rearrangement, ODE uniqueness, and Burchard’s
theorem) are proved in full detail in Sections 2–5 and independently checked numerically in
Layer 3.
3. Layer 3 — Adversarial Independent pytest Suite (tests/test_adversarial.py):
Eight independent tests verify AST purity, manifest SHA-256 integrity, 50-digit agreement
against 65-digit mpmath, direct adaptive quadrature of (Kf ∗ )(x) − λ∗ f ∗ (x) − µ∗ to < 10−12
across all knots and exterior points, direct quadrature of I1 and I2 to < 10−13 , zero violations
across 24 smooth/asymmetric/oscillatory/random adversarial test functions, independent
L-BFGS-B discretization convergence to C3∗ within 10−4 , discrete corollary convergence,
and [−L, L] scaling.

A

Worked 50-Digit Rational Certificates

Table 2 records the certified 50-decimal-digit enclosures produced by verify_zero_float.py,
with deterministic manifest SHA-256
ffd57926b509f3cd30cb563ab4368238baff387ce82c040db0ec841449e1a0e2.
For every constant X, the exact value satisfies Xlo ≤ X ≤ Xhi , where Xhi is obtained by
incrementing the 50th decimal digit of Xlo by 1.
Worked Root-Sign Verification. At the 10-digit rational endpoints tlo = 1785393877
and
1010
1785393878
thi =
, exact zero-float rational evaluation in C06 confirms
1010
G(tlo ) < −3.48 × 10−10 < 0 < +6.31 × 10−11 < G(thi ),
15


Table 2: Certified 50-digit rational lower bounds Xlo (with X ∈ [Xlo , Xlo + 10−50 ]) for all
extremizer constants.
Quantity

Certified lower bound Xlo (exact width ≤ 10−50 )

C3∗
∗
t∗ = tan
√ ϕ∗ ∗
∗
ϕ = 2ω δ
θ∗ = ω ∗ ( 41 − δ ∗ )
ω ∗ = 1/λ∗
λ∗
δ ∗ = a∗ − 12
a∗
A∗
c∗ = f ∗ ( 21 )
I1∗ = ∥f ∗ ∥1
I2∗ = ∥f ∗ ∥22
µ∗
R∗ = ∥f ∗ ∥2 /∥f ∗ ∥1

0.80558985192073900288930943332093377788851821226839
0.17853938778467627772631542368435762629733343546455
0.17667780524668591210543211249054569304833131537463
0.53807469297034509741860310614528449923801482742410
2.65201906858173156332347163229458683965357443887221
0.37707119524400259105016976873240436329675598703903
0.04710753239112225529068713869371746342877593705168
0.54710753239112225529068713869371746342877593705168
0.71794554201462857452328967740119070435275013191940
0.12428113814524455770016106651096452616354494351971
0.67209531749214332107828906011527428278075533402287
0.51544580129867737772534011062701461706754725808757
0.28918482143935926780541805343198826570631616919911
1.06821982437486689811924872365018873205212945700720

consistent with G′ (t∗ ) ≈ 4.12145, t∗ − tlo ≈ 8.4676 × 10−11 , and thi − t∗ ≈ 1.5324 × 10−11 . Likewise,
(52)
(52)
at the 52-digit bisection bracket produced in C06, Ghi (tlo ) < 0 < Glo (thi ). Combined with
Proposition 5.1 and Remark 5.2, this certifies both uniqueness of t∗ and all 50 decimal digits in
Table 2.

References
[1] R. C. Barnard and S. Steinerberger, Three convolution inequalities on the real line with connections to additive combinatorics, J. Number Theory 210 (2020), 217–236, arXiv:1903.08731.
[2] A. Burchard, Cases of equality in the Riesz rearrangement inequality, Ann. of Math. (2) 143
(1996), no. 3, 499–527.
[3] A. Cloninger and S. Steinerberger, On suprema of autoconvolutions with an application to
Sidon sets, Proc. Amer. Math. Soc. 145 (2017), no. 8, 3191–3200.
[4] J. de Dios Pont and J. Madrid, On classical inequalities for autocorrelations and autoconvolutions, arXiv:2106.13873 (2021).
[5] B. Green, The number of squares and Bh [g] sets, Acta Arith. 100 (2001), no. 4, 365–390.
[6] E. H. Lieb and M. Loss, Analysis, 2nd ed., Graduate Studies in Mathematics 14, American
Mathematical Society, Providence, RI, 2001.
[7] J. Madrid and J. P. G. Ramos, On optimal autocorrelation inequalities on the real line, Comm.
Pure Appl. Anal. 20 (2021), no. 1, 203–216, arXiv:2003.06962.
[8] G. Martin and K. O’Bryant, The supremum of autoconvolutions, with applications to additive
number theory, Illinois J. Math. 53 (2009), no. 1, 219–235.

16
