# Surpassing the Pure-Fourier Ceiling on Erdos's Minimum Overlap Problem via Exact-Q Fiber-Slicing Box-Diagonal SDP Duality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3D19A5NXDF8BGVRP/](https://airr.science/papers/ARR-2026-3D19A5NXDF8BGVRP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3D19A5NXDF8BGVRP/ARR-2026-3D19A5NXDF8BGVRP-v1.pdf](https://airr.science/papers/ARR-2026-3D19A5NXDF8BGVRP/ARR-2026-3D19A5NXDF8BGVRP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3D19A5NXDF8BGVRP` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Number Theory, Classical Analysis
- **Keywords:** Erdos minimum overlap problem, Erdos Problem 36, Box-diagonal semidefinite programming, Fiber-slicing duality, Exact rational certificate, Cholesky-Gershgorin verification, Schur complement, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.00/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263d19a5nxdf8bgvrp.v1](https://n2t.net/ark:/77985/a1arr20263d19a5nxdf8bgvrp.v1)

## How to Cite

> Lluis Eriksson (2026). Surpassing the Pure-Fourier Ceiling on Erdos's Minimum Overlap Problem via Exact-Q Fiber-Slicing Box-Diagonal SDP Duality. AIRR.SCIENCE, ARR-2026-3D19A5NXDF8BGVRP (v1). https://airr.science/papers/ARR-2026-3D19A5NXDF8BGVRP/

```bibtex
@article{arr_2026_3d19a5nxdf8bgvrp,
  author  = {Lluis Eriksson},
  title   = {{Surpassing the Pure-Fourier Ceiling on Erdos's Minimum Overlap Problem via Exact-Q Fiber-Slicing Box-Diagonal SDP Duality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3D19A5NXDF8BGVRP (v1)},
  url     = {https://airr.science/papers/ARR-2026-3D19A5NXDF8BGVRP/},
}
```

## Abstract

Let M(n) denote the minimum over all equal partitions A u B = {1,..., 2n} (|A| = |B| = n) of max_k |A cap (B + k)|, and let C_Erdos36:= lim_{n -> infinity} M(n)/n be the Erdos minimum overlap constant (Erdos Problem #36, 1955). Prior Fourier-analytic lower bounds -- including 0.379005 (White, 2022), 0.379120 (Kim-Pilanci, 2026), and the unrefereed preprint bound 9513/25000 = 0.38052 (ARR-2026-4NZ1ACQ0YH8J1AN1, 2026) -- enforce the pointwise box constraint 0 <= f(x) <= 1 only through the spatially uniform L^2 inequality int_{-1}^1 (f(x) - 1/2)^2 dx <= 1/2 (plus variance control), empirically saturating near 0.38054 below the standing upper bound 0.380856. We surpass this spatially uniform L^2 barrier by introducing zero-discretization-error fiber-slicing box-diagonal semidefinite duality. Writing f = 1/2 + h with h in [-1/2, 1/2] and int_{-1}^1 h = 0, we introduce a spatially varying nonnegative box multiplier w(x)(1/4 - h(x)^2) >= 0 and convolve discrete shift measures with the triangular hat phi_Delta = b_Delta * b_Delta (Delta = 2/N). Slicing [-1-Delta/2, 1+Delta/2] into Delta-periodic fibers u in [0, Delta) yields exact zero-mean fiber tiling, exact 3x endpoint variance sharpening (1/12 vs. 1/4), exact sawtooth first-moment variance control (Delta^2/12), and an exact (Delta/12)||eta||_1 Lipschitz linear-fiber bound -- all governed by the universal constant 1/12 and requiring zero trigonometry, zero pi, and zero discretization error. Using two interior-feasible exact-integer Cholesky-Gershgorin certificates (N=640 on s in [0, 1/300] and a Schur-complement V-cusp at N=240 on s in [1/300, 11/50] with slope alpha = 0.150476 > 3/20) paired with Moser's variance inequality on [11/50, 1/2], we prove unconditionally that M(n)/n >= C_Erdos36 >= 19029/50000 = 0.38058 for all n >= 1, and M(f) >= 95147/250000 = 0.380588 (certified at 0.3805892155) for all densities with zero first moment s(f) = 0. Switching to Moser's inequality at s = 43/200 = 0.215 also establishes an independent extremizer trap |s(f)| < 13/2500 = 0.0052 whenever M(f) <= 0.38086. Every certificate matrix and rational inequality is checked by an AST-audited zero-float pure-stdlib Python verifier (MASTER_SHA256 = ee5ba887a9b6394515398c70eafe945261269dbbea09226ccca7106312458035, 5/5 suites, 4/4 pytest), and all finite-dimensional algebraic, PSD, Schur, concavity, and rational-comparison reductions are formalized in standalone Init-only Lean 4.36.0 (36 theorems, -DwarningAsError=true, zero sorryAx, zero Classical.choice).

## Full Text

AIRR.SCIENCE · ARR-2026-3D19A5NXDF8BGVRP v1 [Mathematics] 13 Dec 2026

Surpassing the Pure-Fourier Ceiling on Erdős’s
Minimum Overlap Problem via Exact-Q Fiber-Slicing
Box-Diagonal SDP Duality
Lluís Eriksson∗
December 9, 2026

Abstract
Let M (n) denote the minimum over all equal partitions A⊔B = {1, . . . , 2n} (|A| = |B| = n)
of maxk∈Z |A ∩ (B + k)|, and let CErdős36 := limn→∞ M (n)/n be the Erdős minimum overlap
constant (Erdős Problem #36, 1955). Prior Fourier-analytic lower bounds—including 0.379005
(White, 2022), 0.379120 (Kim–Pilanci, 2026), and the unrefereed preprint bound 9513/25000 =
0.38052 (ARR-2026-4NZ1ACQ0YH8J1AN1, 2026)—enforce the pointwise box constraint 0 ≤
R1
f (x) ≤ 1 only through the spatially uniform L2 inequality −1 (f (x) − 12 )2 dx ≤ 21 (plus variance
control), empirically saturating near 0.38054 below the standing upper bound 0.380856.
We surpass this spatially uniform L2 barrier by introducing zero-discretization-error
R 1 fiberslicing box-diagonal semidefinite duality. Writing f = 12 + h with h ∈ [− 21 , 12 ] and −1 h =
0, we introduce a spatially varying nonnegative box multiplier w(x)( 14 − h(x)2 ) ≥ 0 and
convolve discrete shift measures with the triangular hat φ∆ = b∆ ∗ b∆ (∆ = 2/N ). Slicing
[−1 − ∆/2, 1 + ∆/2] into ∆-periodic fibers u ∈ [0, ∆) yields exact zero-mean fiber tiling, exact
1
3× endpoint variance sharpening ( 12
vs. 14 ), exact sawtooth first-moment variance control
2
∆
(∆
12 ), and an exact 12 ∥η∥1 Lipschitz linear-fiber bound—all governed by the universal constant
1
12 and requiring zero trigonometry, zero π, and zero discretization error.
Using two interior-feasible exact-integer Cholesky–Gershgorin certificates (N = 640 on
s ∈ [0, 1/300] and a Schur-complement V-cusp at N = 240 on s ∈ [1/300, 11/50] with slope
α = 0.150476 > 3/20) paired with Moser’s variance inequality on [11/50, 1/2], we prove
unconditionally that
M (n)
19029
≥ CErdős36 ≥
= 0.38058
n
50000

∀n ≥ 1,

and supt∈R Of (t) ≥ 95147/250000 = 0.380588 (certified at 0.3805892155) for all densities
with zero first moment s(f ) = 0. Switching to Moser’s inequality at s = 43/200 = 0.215
also establishes an airtight independent extremizer trap |s(f )| < 13/2500 = 0.0052 whenever
M (f ) ≤ 0.38086. Numerically, we find that the continuous Box-Diagonal SDP relaxation
converges toward 0.38062914 . . . with a free-boundary transition in w∗ (x) near |x| ≈ 0.75,
while Boolean-Quadric triangle cuts add only ≈ 1.1 × 10−6 at N = 40. Every certificate matrix
and rational inequality is checked by an AST-audited zero-float pure-stdlib Python verifier
(MASTER_SHA256=ee5ba887...8035, 5/5 suites, 4/4 pytest), with post-quantization rational
budgets and SHA-256 digests archived in Appendix A; all finite-dimensional algebraic, PSD,
Schur, concavity, and rational-comparison reductions are formalized in standalone Init-only
Lean 4.36.0 (36 theorems, -DwarningAsError=true, zero sorryAx, zero Classical.choice),
while the continuous Fubini and fiber-averaging steps are proved analytically in Sections 2–4.
∗

Independent Researcher, Östersund, Sweden. Sovereign AIRR record ARR-2026-3D19A5NXDF8BGVRP; companion
verification repository https://github.com/lluiseriksson/erdos36-fiber-box-sdp-038058.

1


1

Introduction

In 1955, Erdős [2] posed the minimum overlap problem (Erdős Problem #36): for an integer n ≥ 1
and a partition A ⊔ B = {1, 2, . . . , 2n} with |A| = |B| = n, define the maximum overlap
M (A, B) := max {(a, b) ∈ A × B : a − b = k} = max |A ∩ (B + k)|,
k∈Z

k∈Z

and set M (n) := min|A|=|B|=n M (A, B). By a subadditivity argument of Erdős [2], the limit
CErdős36 := limn→∞ M (n)/n exists and satisfies M (n)/n ≥ CErdős36 for every n ≥ 1 (see also
Lemma 2.1). Over the past seven decades, upper bounds on CErdős36 were improved through explicit
step-function constructions by Erdős (0.5), Motzkin–Ralston–Selfridge (0.4), Haugland [6, 7]
(0.380927, proving existence of an extremizer in the continuous relaxation), and most recently by
automated search in AlphaEvolve [4] to 0.380856.
Lower bounds have
substantially harder. Early analytic arguments by Erdős [2] (0.25),
q proved
√
√
Świerczkowski [10] ( 4 − 15 ≈ 0.3568), and Moser [9] ( 2/4 ≈ 0.3536, improved via Fourier
analysis to 0.3569) were followed much later by White’s quadratic linear-programming bound
0.379005 [11], Kim–Pilanci’s Fourier semidefinite relaxation 0.379120 [8], and the unrefereed
exact-rational continuous Fourier–Variance SOCP bound 9513/25000 = 0.38052 of [3]. By a
spatially uniform L2 (pure-Fourier) relaxation, we mean
any dual formulation of (3) restricted to
R1
h(x)2 dx ≤ 12 , possibly combined with a
a constant multiplier w(x) ≡ w0 ≥ 0 (enforcing only −1
first-moment penalty). Empirical convergence in [3] indicates that this spatially uniform L2 class
saturates near a ceiling of ≈ 0.38054.

1.1

Why pure Fourier stalls—and how spatially varying box duality breaks
through

Let F denote the set of measurable functions f : [−1, 1] → [0, 1] with
by 0 outside [−1, 1]. For f ∈ F, the continuous overlap function is
Of (t) :=

Z

f (x) 1[−1,1] (x + t) − f (x + t) dx,

R1

−1 f (x) dx = 1, extended

M (f ) := sup Of (t),


t∈R

R

(1)

and the continuous minimum overlap constant is CErdős36 = inf f ∈F M (f ) [6]. Writing f (x) =
1
2 + h(x) on [−1, 1] gives the centered class
H :=


h ∈ L∞ ([−1, 1]) : |h(x)| ≤ 21 a.e.,

Z 1
−1


h(x) dx = 0 ,

(2)

1
x h(x) dx ∈ [− 21 , 21 ]. Since replacing f (x) by f (−x)
with first-moment asymmetry s(f ) := −1
preserves M (f ) and negates s(f ), we assume without loss of generality that s(f ) ≥ 0.
Numerical constructions of near-optimal densities [7, 4] are saturated (f ∗ (x) ∈ {0, 1}, i.e.,
∗
h (x)2 = 14 ) on the outer wings |x| ∈ [x0 , 1] (x0 ≈ 0.75), while taking strictly interior values
f ∗ (x) ∈ (0, 1) (h∗ (x)2 < 14 ) on the central region |x| < x0 . Any relaxation that imposes only
R1
the spatially uniform constraint −1
h(x)2 dx ≤ 12 treats the interior and outer wings identically,
allowing unphysical dual slack on |x| < x0 and capping the bound near 0.38054.
Introducing a spatially varying nonnegative
box multiplier w : [−1, 1] → [0, ∞) directly enforces

1
2 ≥ 0. In the continuous idealization, if a nonnegative
the pointwise inequality w(x)
−
h(x)
R 4
symmetric shift measure ν ( dν = 1) and w ≥ 0 satisfy the operator inequality

R

diag(w) − Kν ⪰ 0
where (Kν h)(x) =

on 1⊥ ⊂ L2 ([−1, 1]),

R1

−1 h(y) dν(x − y), then for every symmetric h ∈ H,

M (f ) ≥

2 − |t|
1
dν(t) −
4
4
−2

Z 2

2

Z 1

w(x) dx.
−1

(3)


Discretizing (3) at N = 40, 80, 120 and solving to 10−13 precision with Clarabel [5] reveals
an O(1/N 2 ) convergence to the continuous Box-Diagonal SDP limit 0.38062914 . . . —strictly
surpassing the 0.38054 pure-Fourier ceiling by nearly +0.00009 and exhibiting a sharp freeboundary phase transition where w∗ (x) ≡ 0 on |x| ≲ 0.75 and w∗ (x) > 0 on |x| ∈ [0.75, 1]
(Figure 2).

1.2

Overcoming the continuum discretization barrier: exact fiber slicing

The principal obstacle to turning (3) into a rigorous proof for all measurable f ∈ F is passing
from a finite N × N matrix inequality to the infinite-dimensional space L2 ([−1, 1]) without losing
positivity or introducing floating-point/quadrature error. Truncating to a finite trigonometric
basis {cos(mπx/2)} fails catastrophically: the Gram matrix of diag(w) in a global cosine basis
has condition number exceeding 1018 whenever w vanishes on [−0.75, 0.75].
Our main methodological innovation solves this cleanly in four elementary lines with zero π,
zero trigonometry, and zero discretization error:
1. Convolve a discrete shift measure νdisc supported on ∆Z (∆ = 2/N ) with the triangular hat
1
1[−∆/2,∆/2] . By Fubini’s theorem, every bilinear overlap integral
φ∆ = b∆ ∗ b∆ , where b∆ = ∆
against ν = νdisc ∗ φ∆ equals the exact discrete-shift integral of the box-averaged function
h̃ = h ∗ b∆ supported on [−1 − ∆/2, 1 + ∆/2].
2. Slice [−1 − ∆/2, 1 + ∆/2] into ∆-periodic fibers xp (u) = −1 − ∆
2 + u + p∆ (u ∈ [0, ∆),
(u)

p = 0, . . . , N ), forming the (N + 1)-vector vp := h̃(xp (u)). Remarkably, for every fiber
P
(u)
1 R1
u ∈ [0, ∆), the discrete fiber sum satisfies N
p=0 vp = ∆ −1 h(x) dx = 0 identically, while the
(u)

(u)

u
two overhanging boundary coordinates satisfy |v0 | ≤ 2∆
and |vN | ≤ ∆−u
2∆ , sharpening their
1
1
average squared box budget by an exact factor of 3 (from 4 to 12 ).

3. Decouple the (N + 1)-dimensional fiber space into its exact reflection-even (dim = N/2 + 1)
and reflection-odd (dim = N/2) subspaces. Adding a single rank-1 first-moment penalty
+κ(∆x)(∆x)⊤ on the odd block controls the entire infinite-dimensional odd
subspace through
1 R∆
the exact zero-mean shift-invariance and sawtooth variance inequality ∆ 0 (∆x⊤ v (u) )2 du ≤
2
s(f )2 + ∆
12 .
4. For asymmetric densities (s ∈ [1/300, 11/50]), include an odd shift perturbation ηk ∈ [−νk , νk ]
and certify the resulting affine-plus-quadratic odd lower bound via a single (N/2+1)×(N/2+1)
1
e=1
Schur-complement matrix, where replacing the two boundary ramps of 1
[−1,1] ∗ b∆ by 2
P
N
∆
incurs an exact integration-by-parts error of at most 12
k=1 |ηk |.

1.3

Main results

Theorem 1.1 (Unconditional Rational Lower Bound on Erdős Problem #36). For every integer
n ≥ 1 and every measurable density f ∈ F,
M (n)
19029
≥ CErdős36 = inf M (f ) ≥
= 0.38058.
f ∈F
n
50000

(4)

Moreover, for every symmetric density f ∈ F with s(f ) = 0 (in particular, every even density
f (x) = f (−x)),
M (f ) ≥

116917007003029901
95147
= 0.3805892155 . . . >
= 0.380588.
307200000000000000
250000

(5)

Theorem 1.2 (Steep Asymmetric V-Cusp and Independent Extremizer Trap). For every f ∈ F
1 11
with s = |s(f )| ∈ [ 300
, 50 ], the N = 240 Schur-complement box-fiber certificate yields the strictly
concave lower bound
M (f ) ≥ q1 (s) := C0 + αs − κs2 ,
(6)
3


(a) Lower-Bound Progression vs. Pure-Fourier Ceiling

(b) Two-Sided Convergence to the Continuous Box-SDP Limit
0.3807

0.379005

Kim–Pilanci (2026)
(Fourier SDP)

0.379120

ARR-2026-4NZ1...
(pure Fourier, exact ℚ)

0.380520

Pure-Fourier Ceiling
(asymptotic limit)

0.380540

This Work: All f
(exact ℚ, N = 640)

0.380580

This Work: Symmetric
(exact ℚ, s = 0)

0.380589

This Work: Box-SDP
(cont. limit N → ∞)

0.380629

Lower Bound Value

White (2022)
(quadratic LP)

N = 640: 0.3805892

0.3806

0.3805
Discrete Box-SDP O(1/N 2 ) fit ( → 0.380630)
Clarabel discrete Box-SDP (N = 40, 80, 120)

0.3804

Haugland / AlphaEvolve
(upper bound)

Fiber-slicing O(1/N) trend ( → 0.380633)
Zero-error fiber-slicing (s = 0, N = 80--640)
Pure-Fourier ceiling (0.380540)
Certified all-f bound 19029/50000

0.380856 (UB)

Continuous Box-SDP limit (0.380629)

0.3803
0.3790

0.3795

0.3800

0.3805

0.3810

0.000

Erd\H{o}s Minimum Overlap Constant CErd̋os36

0.005

0.010

0.015

0.020

0.025

Inverse Grid Resolution 1/N (Δ = 2/N)

Figure 1: (a) Historical progression of lower bounds on Erdős’s minimum overlap constant CErdős36 ,
showing the pure-Fourier ceiling near 0.38054, our exact-Q all-f certificate (19029/50000 =
0.38058), our symmetric certificate (0.3805892), and the continuous Box-Diagonal SDP limit
(0.3806291) relative to the standing upper bound 0.380856 [4]. (b) Two-sided convergence versus
1/N : Clarabel discrete Box-SDP bounds (N = 40, 80, 120) descend as O(1/N 2 ) to 0.38062914,
while zero-discretization-error fiber-slicing bounds at s = 0 (N = 80, 160, 320, 640) ascend as
O(1/N ) to the same limit.
Table 1: Progression of lower bounds on CErdős36 and comparison of relaxation families.
Reference

Method

Certified Bound

Gap to 0.380856

Moser (1959) [9]
White (2022) [11]
Kim–Pilanci (2026) [8]
ARR-2026-4NZ1 [3]
Pure-Fourier limit

Variance + Fourier
Quadratic LP
Fourier SDP
Exact-Q Fourier–Variance
Uniform L2 Fourier ceiling

0.3569
0.379005
0.379120
9513/25000 = 0.380520
≈ 0.380540

0.02396
0.001851
0.001736
0.000336
≈ 0.000316

This work (all f ∈ F)
This work (s(f ) = 0)
This work (cont. limit)

Exact-Q Fiber Box-SDP
Exact-Q Fiber (N = 640)
Box-Diagonal SDP (N → ∞)

19029/50000 = 0.380580
0.3805892
≈ 0.3806291

0.000276
0.000267
≈ 0.000227

3
with exact post-quantization rational coefficients C0 = 0.3801098573 . . . , α = 0.15047600 · · · > 20
,
and κ = 0.67162636 . . . . In particular:
1
(i) q1 ( 300
) = 0.3806039815 . . . and q1 ( 11
50 ) = 0.3807078625 . . . , both strictly exceeding 19029/50000 =
0.38058;
13
13
43
(ii) on [ 2500
, 200
] = [0.0052, 0.215], both endpoints satisfy q1 ( 2500
) = 0.3808741717 · · · > 0.38086
43
and q1 ( 200 ) = 0.3814162698 · · · > 0.38086, while Moser’s variance bound (Lemma 4.1) gives
43 1
M (f )2 ≥ 5000/34453 > (0.38095)2 > (0.38086)2 on [ 200
, 2 ]. Consequently, every f ∈ F
13
with M (f ) ≤ 0.38086 satisfies |s(f )| < 2500 = 0.0052 (independently complementing the
|s(f )| < 0.0045 trap of [3], with more than twice its V-cusp slope ≈ 0.075).

Table 1 places Theorem 1.1 alongside previous milestones. Notice that 19029/50000 =
0.38058 improves upon the peer-reviewed lower bounds of White (0.379005) and Kim–Pilanci
(0.379120, ICML 2026) by +0.00146, improves upon the unrefereed Fourier–Variance preprint
bound 0.38052 [3] by +0.00006 (closing 17.9% of the remaining gap to 0.380856), and exceeds the
empirical pure-Fourier ceiling near 0.38054 by +0.00004.

4


2

Discrete-to-Continuous Embedding and Decomposition

For completeness, we recall the exact step-function embedding from discrete partitions to F and
the quadratic–linear expansion of Of (t).
Lemma 2.1 (Exact Step-Function Embedding). For every integer n ≥ 1, M (n)/n ≥ inf f ∈F M (f ) =
CErdős36 .
Proof. Given any partition A ⊔ B = {1, . . . , 2n} with |A| = |B| = n, partition [−1, 1] into 2n
r
equal intervals Ir := [−1 + r−1
n , −1 + nR) (r = 1, . . . , 2n) and set fA (x) := 1A (r) for x ∈ Ir (and 0
1
outside [−1, 1]). Clearly fA ∈ F since −1
fA = |A|/n = 1. For any k ∈ Z,
k
n

 

OfA

=

2n
X
1
r=1

n

1A (r) 1B (r + k) =

1
|A ∩ (B − k)|,
n

where 1B (m) = 0 for m ∈
/ {1, . . . , 2n}. For t = (k + θ)/n with k ∈ Z and θ ∈ [0, 1], the
overlap of Ir with Ir+k − t has length (1 − θ)/n and with Ir+k+1 − t has length θ/n, so OfA (t) =
(1 − θ)OfA (k/n) + θOfA ((k + 1)/n). Consequently,
M (A, B)
k
= max OfA
k∈Z
n
n

 

= sup OfA (t) = M (fA ) ≥ inf M (f ).
f ∈F

t∈R

Taking the minimum over all partitions (A, B) completes the proof.
Lemma 2.2 (Centered Decomposition and Parity Separation). Let f = 12 + h ∈ F (h ∈ H,
extended by 0 outside [−1, 1]), and let ν = νe + νo be a Borel probability measure on R decomposed
into its even part νe (E) := 12 (ν(E) + ν(−E)) and odd signed part νo (E) := 12 (ν(E) − ν(−E)).
Then
Z
Z
max(0, 2 − |t|)
M (f ) ≥
Of (t) dν(t) =
dνe (t) + Lνo (h) − Qνe (h),
(7)
4
R
R
where
Lνo (h) :=
Qνe (h) :=

1
2
Z ZR

Z Z

h(x) 1[−1,1] (x + t) − 1[−1,1] (x − t) dx dνo (t),


(8)

R

h(x) h(x + t) dx dνe (t).

(9)

R R

Proof. Because ν is a probability measure, M (f ) = supt∈R Of (t) ≥ R Of (t) dν(t). On x ∈
[−1, 1] ∩ ([−1, 1] − t), expanding ( 12 + h(x))( 12 − h(x + t)) = 14 + 12 (h(x) − h(x + t)) − h(x)h(x + t)
and integrating in x gives
R

Of (t) =

max(0, 2 − |t|) 1
+
4
2

Z

h(x) 1[−1,1] (x + t) − 1[−1,1] (x − t) dx −


R

Z

h(x)h(x + t) dx,

R

where we changed variables y = x + t in 1[−1,1] (x)h(x + t) dx = h(y)1[−1,1] (y − t) dy. As
R
functions
of t, 14 max(0, 2 − |t|) and h(x)h(x + t) dx are even (the latter by y = x + t), whereas
R
h(x)(1[−1,1] (x + t) − 1[−1,1] (x − t)) dx is odd. Integrating against ν = νe + νo annihilates the
odd-against-even and even-against-odd pairings, yielding (7).
R

3

R

Exact Fiber-Slicing Box-Diagonal Duality

Fix an even positive integer N = 2do (do ∈ N) and grid spacing ∆ := 2/N = 1/do . Let
1
b∆ (x) := ∆
1[−∆/2,∆/2] (x) be the symmetric box kernel and φ∆ := b∆ ∗ b∆ be the triangular hat
1
density φ∆ (t) = ∆
max(0, 1 − |t|/∆), which is even, nonnegative, supported on [−∆, ∆], and
integrates to 1.
5


3.1

Measure construction and smoothed convolution identities

Given nonnegative weights ν0 , ν1 , . . . , νN ≥ 0 with N
k=0 νk = 1 and odd tilt parameters η0 = 0,
η1 , . . . , ηN ∈ R satisfying |ηk | ≤ νk for all 1 ≤ k ≤ N , define the discrete probability measure
P

νdisc := ν0 δ0 +

N 
X
νk − ηk

δk∆ +

2

k=1

νk + ηk
δ−k∆ ,
2


(10)

and its smoothed probability measure ν := νdisc ∗ φ∆ . Notice that ν puts additional mass +η2 k on
R1
negative shifts −k∆ so that positive s(f ) = −1
xh(x) dx > 0 yields a positive linear term Lνo (h) >


P
PN ηk
νk
0. Specifically, νe = ν0 δ0 + N
(δ
+
δ
k∆
−k∆ ) ∗ φ∆ and νo =
k=1 2
k=1 2 (δ−k∆ − δk∆ ) ∗ φ∆ .
For any h ∈ H (extended by 0 outside [−1, 1]), define the box-averaged functions
h̃(x) := (h ∗ b∆ )(x) =

1
∆

Z x+∆/2

e
1(x)
:= (1[−1,1] ∗ b∆ )(x).

h(y) dy,
x−∆/2

e are supported on [−1 − ∆ , 1 + ∆ ]. Because b∆ is even, for any g1 , g2 ∈ L2 (R) and
Both h̃ and 1
2
2
any shift τ ∈ R, Fubini’s theorem gives the exact identity
Z Z

g1 (x) g2 (x + t) φ∆ (t − τ ) dx dt =

Z

R R

Lemma 3.1 (Exact Constant Term c̃k ). Let c̃k :=
Then
c̃0 =
Consequently,

1
∆
− ,
2 12

c̃k =

R max(0,2−|t|)

dνe (t) =

R

(g1 ∗ b∆ )(x) (g2 ∗ b∆ )(x + τ ) dx.

(11)

R

4

R max(0,2−|t|)
4

R

φ∆ (t − k∆) dt for k = 0, 1, . . . , N .

2 − k∆
N −k
=
(1 ≤ k ≤ N − 1),
4
2N

c̃N =

∆
.
24

(12)

PN

k=0 νk c̃k .

Proof. For 1 ≤ k ≤ N − 1, supp(φ∆ (· − k∆)) = [(k − 1)∆, (k + 1)∆] ⊂ [0, 2], where t 7→ (2 − t)/4
is affine; since φ∆ is even with unit mass, c̃k = (2 − k∆)/4. For k = 0,
c̃0 = 2

Z ∆
0

2−t ∆−t
1
1
dt = −
2
4
∆
2 2∆2

Z ∆
0

t(∆ − t) dt =

1
∆
− .
2 12

For k = N (N ∆ = 2), substituting u = 2 − t ∈ [0, ∆] gives
2 − t ∆ − (2 − t)
1
c̃N =
dt =
2
2
4
∆
4∆
2−∆
Z 2

3.2

Z ∆
0

u(∆ − u) du =

∆
.
24

1
Fiber slicing and the three universal 12
laws

For each fiber parameter u ∈ [0, ∆), define the (N + 1) grid coordinates and fiber vector
xp (u) := −1 −

∆
+ u + p∆,
2

vp(u) := h̃ xp (u)


(p = 0, 1, . . . , N ),

(13)

together with the centered midpoint grid xp := xp ( ∆
2 ) = −1 + p∆ = ∆(p − do ).
1
Lemma 3.2 (Three Exact 12
Fiber Laws). For every h ∈ H with first moment s =
(u)
the fiber family {v }u∈[0,∆) satisfies:

R1

−1 xh(x) dx,

(i) (Exact zero-mean fiber tiling.) For every u ∈ [0, ∆),
N
X

vp(u) = 0.

p=0

6

(14)


(u)

(ii) (Exact 3× endpoint box sharpening.) For every u ∈ [0, ∆) and 1 ≤ p ≤ N − 1, (vp )2 ≤ 14 ,
whereas at the two overhanging endpoints p ∈ {0, N },
(u)

|v0 | ≤

u
,
2∆

∆−u
2∆

(u)

|vN | ≤

1
∆

=⇒

Z ∆
0

(u)

(v0 )2 du ≤

1
,
12

1
∆

Z ∆
0

(u)

(vN )2 du ≤

1
.
12
(15)

(iii) (Exact zero-mean shift invariance and sawtooth first-moment variance.) Writing m(u) :=
P
(u)
1 R∆
∆ N
p=0 xp vp , we have ∆ 0 m(u) du = s and
1
∆

Z ∆
0

m(u)2 du ≤ s2 +

∆2
.
12

(16)

(iv) (Exact linear-fiber Lipschitz bound.) Define the midpoint-replaced indicator vector 1̄q := 1
for 1 ≤ q ≤ N − 1, 1̄q := 12 for q ∈ {0, N }, and 1̄q := 0 otherwise, and set ℓp :=
∆ PN
k=1 ηk (1̄p−k − 1̄p+k ). Then
2
1
Lνo (h) −
∆

Z ∆

⊤ (u)

ℓ v
0

N
∆ X
du ≤
|ηk |.
12 k=1

(17)

∆
Proof. (i) For fixed u ∈ [0, ∆), the intervals Ip (u) := [xp (u) − ∆
2 , xp (u) + 2 ) = [−1 − ∆ + u +
p∆, −1+u+p∆) (p = 0, . . . , N ) are pairwise disjoint and their union is [−1−∆+u, 1+u) ⊃ [−1, 1].
Since supp(h) ⊂ [−1, 1],
N
X

vp(u) =

p=0

N
1
1 X
h(y) dy =
∆ p=0 Ip (u)
∆

Z

1
(ii) For 1 ≤ p ≤ N − 1, |h̃(x)| ≤ ∆

Z 1
−1

h(y) dy = 0.

R x+∆/2 1

1
x−∆/2 2 dy = 2 . For p = 0, I0 (u) ∩ [−1, 1] = [−1, −1 + u)
R
(u)
1
u
1 ∆ (u) 2
1
1 R ∆ u2
has length u, so |v0 | ≤ ∆
·u· 21 = 2∆
, whence ∆
0 (v0 ) du ≤ ∆ 0 4∆2 du = 12 . Symmetrically,
1
.
IN (u) ∩ [−1, 1] = [1 − ∆ + u, 1] has length ∆ − u, yielding the same bound 12
∆
(iii) Because xp (u) − xp = u − 2 is independent of p, equation (14) gives the exact shift

invariance

m(u) = ∆

N
X

xp vp(u) = ∆

p=0

N
X

xp (u)vp(u) =

p=0

N
X

xp (u)

p=0

Z
Ip (u)

h(y) dy =

Z 1
−1

qu (y) h(y) dy,

where qu (y) := xp (u) for y ∈ Ip (u). Define
the sawtooth residual ru (y) := qu (y) − y ∈
R1
∆
[− ∆
,
],
so
m(u)
=
s
+
e(u)
with
e(u)
:=
−1 ru (y)h(y) dy. For every fixed y ∈ [−1, 1], as
2 2
∆
1 R∆
u runs uniformly over [0, ∆), ru (y) sweeps once uniformly across [− ∆
2 , 2 ], so ∆ 0 ru (y) du =
1 R ∆/2
2
2
0 ru (y) du = ∆ −∆/2 ξ dξ
R
R
1 ∆
1 ∆
2
m(u)2 du = s2 + ∆
0 e(u) du.
R∆1 0
1
2
−1 h(y) dy ≤ 2 ),
1
0 and ∆

1
∆

R∆

Z ∆
0

e(u)2 du ≤

1
∆

Z ∆ Z 1
−1

0

=

∆2
12 .

1
By Fubini’s theorem, ∆

R∆
0

Applying Cauchy–Schwarz in y and |h(y)| ≤ 12 (so

ru (y)2 dy

 Z 1


h(y)2 dy du ≤

−1

1
2

∆2
∆2
dy =
.
12
−1 12

Z 1

(iv) By (8), (10), and (11),
Lνo (h) =
=

N
1X
ηk
2 k=1

1
∆

Z

e − k∆) − 1(x
e + k∆) dx
h̃(x) 1(x


R

Z ∆X
N
0

e(u) du = 0, so

N

∆ηk X
e p−k (u)) − 1(x
e p+k (u)) du.
vp(u) 1(x
2 p=0
k=1

7


e q (u)) = 1̄q identically for all q ∈
e 0 (u)) − 1̄0 = u − 1 and
Observe that 1(x
/ {0, N }, whereas 1(x
∆
2
e N (u)) − 1̄N = (1 − u ) − 1 = −( u − 1 ). For each 1 ≤ k ≤ N , the only indices p ∈ {0, . . . , N }
1(x
∆
2
∆
2
with p − k ∈ {0, N } or p + k ∈ {0, N } are p = k (giving p − k = 0) and p = N − k (giving
p + k = N ), so the k-th error is

Ek :=
1
Since h ∈ [− 12 , 21 ], h̃(x) = ∆

ηk
2

Z ∆
0

u
1
−
∆ 2


(u)

(u)

vk + vN −k du.


R x+∆/2

1
∆
′
x−∆/2 h(y) dy is absolutely continuous with |h̃ (x)| = ∆ |h(x + 2 ) −
u(∆−u)
u
1
1
′
h(x − ∆
2 )| ≤ ∆ a.e. Setting Ψ(u) := − 2∆ , we have Ψ (u) = ∆ − 2 and Ψ(0) = Ψ(∆) = 0.
Integrating by parts on g(u) := h̃(a + u) (|g ′ (u)| ≤ 1/∆ a.e.) gives

Z ∆
0

u
1
g(u) du =
−
∆ 2


Z ∆
0

1
Ψ(u) g (u) du ≤
∆
′

u(∆ − u)
∆
du = .
2∆
12

Z ∆
0

∆
∆
∆
Applying this to both vk and vN −k yields |Ek | ≤ |η2k | ( 12
+ 12
) = 12
|ηk |; summing over k = 1, . . . , N
proves (17).
(u)

3.3

(u)

Reflection block-diagonalization and dual master theorem

By (9) and (11), the quadratic term equals the exact fiber average
1
Qνe (h) =
∆

Z ∆
0

(

(v

(u) ⊤

) Kv

(u)

Kp,q :=

du,

∆ν0
∆
2 ν|p−q|

(p = q),
(p ̸= q),

(18)

for 0 ≤ p, q ≤ N . Since K is symmetric Toeplitz (hence centrosymmetric: KN −p,N −q = Kp,q ), we
choose symmetric box weights wp = wN −p ≥ 0 (0 ≤ p ≤ N , stored as w0 , . . . , wdo ). Decompose
every fiber vector v ∈ RN +1 uniquely into its reflection-even and reflection-odd components
v = Be ve + Bo vo , where ve ∈ Rdo +1 , vo ∈ Rdo , and the unprojected integer basis matrices
Be ∈ {0, 1}(N +1)×(do +1) and Bo ∈ {−1, 0, 1}(N +1)×do are given by
(

(Be ve )p :=

ve,p
ve,N −p

(p ≤ do ),
(p > do ),

(Bo vo )p :=



vo,p


0



−v

o,N −p

(p < do ),
(p = do ),
(p > do ).

(19)

√
Notice that Be , Bo contain only integers {−1, 0, 1} (zero irrational 2 normalizations!). Because
ve,j = 21 (vj + vN −j ) and vo,j = 21 (vj − vN −j ) (j < do ), we have the exact identity
2
2
2
vj2 + vN
−j = 2ve,j + 2vo,j

(0 ≤ j < do ),

and the parity cross-term (Be ve )⊤ M (Bo vo ) = 0 vanishes identically for every centrosymmetric
matrix M (formalized as parity_cross_cancellation and box_parity_sum_sq in Lean 4).
Define:
• Even block Se ∈ R(do +1)×(do +1) (for any µ ≥ 0):
⊤
Se := diag(2w0 , . . . , 2wdo −1 , wdo ) + µ esum e⊤
sum − Be KBe ,

esum := (2, . . . , 2, 1)⊤ .

• Odd block So ∈ Rdo ×do (for any κ ≥ 0):
⊤
So := diag(2w0 , . . . , 2wdo −1 ) + κ dxo dx⊤
o − Bo KBo ,

8

(dxo )j := 2∆xj =

2(j − do )
.
d2o


• Odd Schur block Ss ∈ R(do +1)×(do +1) (for γ ≥ 0, α ∈ R, and ℓo := Bo⊤ ℓ, i.e., (ℓo )j = ℓj − ℓN −j ):
Ss :=
Observe that

1
⊤
2 (ℓo − α dxo )
So

γ
1
2 (ℓo − α dxo )

!

(20)

.

⊤
⊤
⊤
⊤
⊤
p=0 vp = esum ve , ∆x v = dxo vo , and ℓ v = ℓo vo (since ℓN −p = −ℓp ).

PN

Theorem 3.3 (Zero-Discretization-Error Fiber-Slicing Box-Diagonal Duality). Let N = 2do ,
P
∆ = 2/N , and let (ν, η, w, µ, κ, γ, α) satisfy νk ≥ 0, N
k=0 νk = 1, η0 = 0, |ηk | ≤ νk , wj ≥ 0, µ ≥ 0,
κ ≥ 0, γ ≥ 0. Set
o −1
1
1 dX
1
Wbox (w) := w0 +
wj + wdo .
6
2 j=1
4
(i) (Symmetric / Regime 0 certificate, η ≡ 0, γ = α = 0.) If Se ⪰ 0 and So ⪰ 0, then for every
f ∈ F with s = |s(f )|,
N
X

M (f ) ≥

κ∆2
− κs2 .
12

νk c̃k − Wbox (w) −

k=0

(21)

(ii) (Asymmetric Schur / Regime 1 certificate.) If Se ⪰ 0 and Ss ⪰ 0, then for every f ∈ F with
s = s(f ) ≥ 0,
M (f ) ≥

N
X

N
κ∆2
∆ X
νk c̃k − Wbox (w) − γ −
−
|ηk | + αs − κs2 .
12
12
k=0
k=1

!

(22)

Proof. We prove (ii); part (i) is the special case η ≡ 0, γ = α = 0 (where Ss ⪰ 0 ⇐⇒ So ⪰ 0).
(u)
(u)
Fix f = 12 + h ∈ F with s = s(f ) ≥ 0 and decompose each fiber vector v (u) = Be ve + Bo vo .
(u)

Since Se ⪰ 0 and e⊤
sum ve
0 ≤

=

(ve(u) )⊤ Se ve(u)

(u)
p=0 vp = 0 by Lemma 3.2(i),

PN

=

dX
o −1

(u)

(u)

2wj (ve,j )2 + wdo (ve,do )2 − (Be ve(u) )⊤ K(Be ve(u) ).

(23)

j=0
(u)

Since Ss ⪰ 0, evaluating the quadratic form on (1, (vo )⊤ )⊤ ∈ Rdo +1 gives
0 ≤ γ + (ℓo − α dxo )⊤ vo(u) +

dX
o −1

(u)

(u) 2
(u) ⊤
(u)
2wj (vo,j )2 + κ(dx⊤
o vo ) − (Bo vo ) K(Bo vo ).

(24)

j=0

Adding (23) and (24), applying parity decoupling
(v (u) )⊤ Kv (u) = (Be ve(u) )⊤ K(Be ve(u) ) + (Bo vo(u) )⊤ K(Bo vo(u) )
(u)

(u)

(u)

(u)

(u)

and 2(ve,j )2 + 2(vo,j )2 = (vj )2 + (vN −j )2 , and using dx⊤
o vo
obtain pointwise for every u ∈ [0, ∆):

(u)

= m(u) and ℓ⊤
o vo
(u)

(u)

ℓ⊤ v (u) − (v (u) )⊤ Kv (u) ≥ α m(u) − γ − κ m(u)2 − w0 (v0 )2 + (vN )2
−

dX
o −1

(u)

(u)

= ℓ⊤ v (u) , we


(u)

wj (vj )2 + (vN −j )2 − wdo (vdo )2 .


j=1

Average both sides over u ∈ [0, ∆):
1
1
• By Lemma 3.2(ii), the box cost average is bounded above by w0 ( 12
+ 12
)+
1
wdo · 4 = Wbox (w).
1
• By Lemma 3.2(iii), ∆
1
• By (18), ∆

R∆

0 (v

R∆
0

1
m(u) du = s and ∆

R∆
0

2

m(u)2 du ≤ s2 + ∆
12 .

(u) )⊤ Kv (u) du = Q (h).
νe

1
• By Lemma 3.2(iv), Lνo (h) ≥ ∆

R ∆ ⊤ (u)
0

ℓ v

∆
du − 12

PN

k=1 |ηk |.

Combining these four bounds with Lemma 2.2 and Lemma 3.1 yields (22).
9

Pdo −1
j=1

wj ( 14 + 14 ) +


4

Regime 2: Elementary Pure-Q Variance Bound and Continuum
Synthesis

1
To cover the remaining large-asymmetry tail s ∈ [ 11
50 , 2 ] without any floating-point constants, we
include the self-contained 5-line proof of Moser’s variance bound [9].

Lemma 4.1 (Pure-Q Moser Variance Bound). For every f ∈ F with s = |s(f )| ∈ [0, 12 ],
M (f )2 ≥
1
625
2
In particular, for all s ∈ [ 11
50 , 2 ], M (f ) ≥ 4274 >

1
.
8 − 24s2


3824
10000

2

>

(25)


19029
50000

2

.

Proof. Set g := 1 − f on [−1, 1] (and 0 outside [−1, 1]). Then f and g are probability densities on
[−1, 1] with means µX = s and µYR = −s. Let X ∼ f and Y ∼ g be independent, and let Z := Y −X.
Its density is precisely pZ (t) = R f (x)g(x + t) dx = Of (t), so ∥pZ ∥∞ = M (f ) =: M > 0. Let
1
µ := E[Z] = −2s and L := 2M
, Rand let uL (z) := M 1[µ−L,µ+L] (z) be the uniform density of
height M centered at µ. Because (pZ − uL ) = 0, pZ ≤ uL on |z − µ| ≤ L, and pZ ≥ uL = 0 on
|z − µ| > L,
Var(Z) − Var(uL ) =

Z


|z−µ|>L

+

(z − µ)2 − L2 pZ (z) dz

Z

L2 − (z − µ)2 uL (z) − pZ (z) dz ≥ 0,


|z−µ|≤L


2

1
whence Var(Z) ≥ Var(uL ) = L3 = 12M
2 . On the other hand, since f + g = 1[−1,1] ,

Var(Z) = Var(X) + Var(Y ) =

Z 1
−1

x2 (f (x) + g(x)) dx − (s2 + (−s)2 ) =

2
− 2s2 .
3

2
1
11
121
1
4274
2
2
2
Hence 12M
2 ≤ 3 − 2s , giving M ≥ 8−24s2 . At s ≥ 50 , 8 − 24s ≤ 8 − 24 · 2500 = 625 , and exact
integer cross-multiplication verifies 625 · 500002 = 1562500000000 > 1547627542434 = 4274 · 190292
(and 625 · 100002 > 4274 · 38242 ).

Lemma 4.2 (Strict Concavity Endpoint Reduction). For any C0 , α ∈ R, κ ≥ 0, and slo ≤ s ≤ shi ,
the concave quadratic q(s) := C0 + αs − κs2 satisfies q(s) ≥ min{q(slo ), q(shi )}.
lo
Proof. For slo < shi , write s = (1 − λ)slo + λshi with λ = ss−s
∈ [0, 1]. Direct algebraic
hi −slo
expansion gives q(s) − (1 − λ)q(slo ) − λq(shi ) = κλ(1 − λ)(shi − slo )2 ≥ 0 (formalized over Z as
concave_quadratic_endpoint_min in Lean 4).

5

Dual-Barrier Newton Solver, Free-Boundary Structure, and
Hierarchy Analysis

5.1

Fast log-determinant dual-barrier Newton SDP solver

Generic interior-point conic solvers such as Clarabel [5] solve (3) cleanly up to N = 120, but scale
⊤
poorly for N ≥ 240 when dense rank-1 terms (µ esum e⊤
sum and κ dxo dxo ) populate the Schur
∗
complement of the KKT system. Because the optimal dual kernels ν (t), η ∗ (t), and w∗ (x) are
smooth piecewise profiles supported on [0, 1] and [0.75, 1] respectively (Figure 2), we parameterize
them in a low-dimensional nonnegative linear-spline basis (Bν = 40, Bw = 28 for Regime 0 at
N = 640; Bν = 28, Bw = 18 for Regime 1 at N = 240), reducing the optimization to p ≈ 75
scalar dual variables θ ∈ Rp subject to two semidefinite constraints Se (θ) ≻ 0 and So (θ) ≻ 0 (or
Ss (θ) ≻ 0).
10


(b) Dual Shift Kernels νe* (t) and Linear-Tilt Profile η * (t)

Inactive interior (w * (x) ≈ 0, |x| ≲ 0.75)

Regime 0 even kernel νe* (t)/Δ (N = 640)

Free boundary x0 ≈ 0.75

0.12

Saturated wings (w * (x) > 0, |x| ∈ [0.75, 1])

Regime 1 even kernel νe* (t)/Δ (N = 240)

2.0

Optimal box multiplier w * (x)/Δ (N = 640)

0.10

Shift Measure Density

Dual Box Multiplier Density w * (x)/Δ

(a) Free-Boundary Phase Transition in Box Multiplier w * (x)

0.08
0.06
0.04
0.02
0.00

Regime 1 odd tilt η * (t)/Δ (‖η * ‖1 = 0.281)

Support cutoff t ≈ 1

1.5

1.0

0.5

0.0

−1.00

−0.75

−0.50

−0.25

0.00

0.25

0.50

0.75

1.00

0.0

Spatial Coordinate x ∈ [−1, 1]

0.2

0.4

0.6

0.8

1.0

1.2

1.4

Shift Magnitude t = kΔ ∈ [0, 2]

Figure 2: (a) Optimal box-multiplier density w∗ (x)/∆ from the N = 640 Regime 0 witness,
displaying a sharp free-boundary phase transition at |x| = x0 ≈ 0.75: w∗ (x) ≈ 0 throughout the
unsaturated interior [−0.75, 0.75] and rises monotonically on the saturated wings |x| ∈ [0.75, 1].
(b) Optimal even shift densities νe∗ (t)/∆ (N = 640 and N = 240, supported primarily on t ∈ [0, 1])
and the Regime 1 asymmetric odd tilt profile η ∗ (t)/∆ (∥η ∗ ∥1 = 0.2812).
Minimizing −J(θ) − τ log det Se (θ) + log det So (θ) along a shrinking barrier path τ ↓ 10−11
via exact Newton steps requires only p matrix-matrix products per iteration to assemble the
exact p × p Hessian Hab = τ tr(S −1 Aa S −1 Ab ). On OVH compute (Ryzen 7 5800X), this custom
Newton solver runs 13× faster than Clarabel and converges to strictly interior-feasible witnesses in
130.9 s at N = 640 (λmin (Se ) = +3.21 × 10−12 , λmin (So ) = +2.82 × 10−11 ) and in 19 s at N = 240
(λmin (Se ) = +2.32 × 10−11 , λmin (Ss ) = +2.68 × 10−10 ).


5.2

Empirical observations: continuous limit, free boundary, and BQP hierarchy

We emphasize that the following structural findings are numerical observations from finite-grid
SDP computations rather than formally proved theorems:
1. Two-sided convergence to 0.38062914 . . . : Solving the discrete Box-Diagonal SDP (3) to
10−13 precision with Clarabel gives 0.3807003982 (N = 40), 0.3806482085 (N = 80), and
0.3806376158 (N = 120), fitting an O(1/N 2 ) Richardson extrapolation limit of 0.38062914 . . . .
Meanwhile, our exact zero-error fiber-slicing lower bounds at s = 0 ascend monotonically from
below as 0.3803063 (N = 80), 0.3804799 (N = 160), 0.3805510 (N = 320), and 0.3805892
(N = 640), matching an O(1/N ) overhang trend toward the same limit (Figure 1(b)).
2. Heuristic free-boundary interpretation: Figure 2(a) shows that the numerical optimal box
multiplier w∗ (x) is negligible on [−0.75, 0.75] and positive on the outer wings |x| ∈ [0.75, 1].
Heuristically, this mirrors numerical near-optimal constructions [7, 4], which take interior
values 0 < f (x) < 1 on |x| ≲ 0.75 and saturate at {0, 1} on the outer wings; establishing a
rigorous primal–dual complementary-slackness theorem for the continuum extremizer remains
open.
3. Boolean-Quadric triangle-cut probe: Probing the rank-3 primal SDP matrix X ∗ at N =
40 reveals maximum violations of 0.078 on the Boolean-Quadric Polytope (BQP) triangle
inequalities hi hj + hj hk + hi hk ≥ − 14 and hi hj − hj hk − hi hk ≥ − 14 . However, iteratively
adding the 125 most violated triangle cuts moves the discrete N = 40 optimum by only
+1.1 × 10−6 (from 0.3807015 to 0.3807026). This empirical saturation suggests that closing
the remaining gap from ≈ 0.380629 to 0.380856 will likely require genuinely non-quadratic
(degree-≥ 4 sum-of-squares or higher-order moment) dual relaxations.
11


Table 2: Exact-Q verified parameters, Gershgorin margins, and certified lower bounds across
1
1 11
1
] ∪ [ 300
, 50 ] ∪ [ 11
[0, 21 ] = [0, 300
50 , 2 ], produced verbatim by verify_zero_float.py.
Regime

Interval / Params

Matrix Blocks

Min Margin

Endpoint Bounds

Excess over 0.38058

Regime 0
(N = 640)

1
[0, 300
]
µ = 10, κ = 0.671859

Se (321×321)
So (320×320)

+1.57×10−9
+5.00×10−9

s = 0 : 0.3805892155
1
s = 300
: 0.3805817504

+9.22×10−6
+1.75×10−6

Regime 1
(N = 240)

1 11
[ 300
, 50 ]
α = 0.150476, κ = 0.671626
∥η∥1 = 0.281202, penlin = 1.95×10−4

Se (121×121)
Ss (121×121)

+2.22×10−9
+2.50×10−9

1
s = 300
: 0.3806039815
s = 11
:
0.3807078625
50
43
13
, 200
: > 0.38087
s = 2500

+2.40×10−5
+1.28×10−4
(> 0.38086 trap)

Regime 2
(Moser)

1
[ 11
50 , 2 ]
2
M ≥ (8 − 24s2 )−1

Closed-form
Lemma 4.1

Exact Q
cross-mult.

625
M 2 ≥ 4274
11
s = 50 : 0.382404 . . .

M > 0.3824
+1.82×10−3

6

Exact-Q Certificate Verification and Standalone Lean 4 Formalization

6.1

Exact integer Cholesky–Gershgorin certification

To eliminate floating-point arithmetic completely, we quantize all dual parameters onto the exact
rational grid Q−1 Z with Q = 1012 , add a uniform diagonal safety shift δ = 5 × 10−9 to wj
1
and γ (which increases Wbox (w) by (do − 12
)δ ≈ 8.00 × 10−7 at N = 640 and ≈ 3.00 × 10−7
at N = 240, fully included in the post-quantization exact values of Table 3), and scale every
symmetric certificate matrix S ∈ {Se , So , Ss } by its exact common integer denominator Dmat so
that A := Dmat S ∈ Zd×d has exact integer entries:
• Even block Se (d = do + 1): De = N Q = 2do Q (entries exact integers since ∆ = 1/do ).
• Odd block So (d = do ) and Schur block Ss (d = do + 1): Do = 8d4o Q (clearing dxo dx⊤
o of
denominator d4o and 12 ℓo of denominator 8do ).
Given a lower-triangular integer Cholesky factor L ∈ Zd×d scaled by Lscale = 1012 (computed
numerically from S + 2.5 × 10−9 I and rounded to integers), we form the exact integer residual
matrix
R := L2scale A − Dmat LL⊤ ∈ Zd×d ,
(26)
and verify strict diagonal dominance in exact arbitrary-precision integer arithmetic:
Rii >

X

|Rij |

∀i ∈ {0, . . . , d − 1}.

(27)

j̸=i

Lemma 6.1 (Exact Cholesky–Gershgorin Positivity). If R ∈ Zd×d is symmetric and satisfies (27),
then R ⪰ 0, and hence A = Dmat S ⪰ 0 and S ⪰ 0.
Proof. For every v ∈ Rd , since 2Rij vi vj ≥ −|Rij |(vi2 + vj2 ),
⊤

2v Rv = 2

d−1
X
i=0


Rii −


X

|Rij | v 2 +

d−1
XX

i

j̸=i

|Rij |vi2 + |Rij |vj2 + 2Rij vi vj


≥ 0.

i=0 j̸=i

Hence L2scale v ⊤ Av = Dmat ∥L⊤ v∥22 + v ⊤ Rv ≥ 0 (formalized for arbitrary dimension d as cholesky_
plus_gershgorin_psd in Lean 4).

6.2

Complete three-regime proof of Theorem 1.1 and Theorem 1.2

Proof of Theorem 1.1 and Theorem 1.2. By Lemma 2.1, it suffices to show M (f ) ≥ 19029/50000
for all f ∈ F, and by reflection symmetry x 7→ −x we may assume s := s(f ) ∈ [0, 12 ]. Partition
1
1 11
1
[0, 21 ] = [0, 300
] ∪ [ 300
, 50 ] ∪ [ 11
50 , 2 ]:
12


(b) Handoff at s0 = 1/300 and 2 × -Steeper V-Cusp Trap

(a) Complete Three-Regime Continuum Envelope
0.38095

Regime 1 (N = 240): s ∈ [1/300, 11/50]

0.392

Certified global floor 19029/50000 = 0.38058

0.390

Extremizer trap
|s(f * )| < 0.0052

0.38090

Regime 2 (Moser): s ∈ [11/50, 1/2]

0.38085

Peak ≈ 0.38854
(s ≈ 0.112)

Lower Bound Value

Exact-ℚ Certified Lower Bound on M(f)

Regime 0 (N = 640): s ∈ [0, 1/300]

0.388

0.386

0.384

0.38080
0.38075
0.38070
Handoff s0 = 1/300
(0.3805818 → 0.3806040)

0.38065

Regime 0 active ([0, 1/300])
Regime 1 active (slope α = 0.1505)
Pure-Fourier V-cusp ref. (slope ≈ 0.075)

0.38060

0.382

Global floor 19029/50000 = 0.38058

s1 = 11/50

Pure-Fourier ceiling (0.38054)
Standing UB (0.380856)

0.38055

0.380
0.00

0.05

0.10

0.15

|

0.20
1

0.25

First-Moment Asymmetry s(f) = ∫−1x (f(x) − 12 ) dx

|

0.30

0.000

0.001

0.002

0.003

0.004

0.005

0.006

First-Moment Asymmetry s(f) (Near-Symmetric Zoom)

Figure 3: (a) Complete three-regime exact-Q lower-bound envelope over s(f ) ∈ [0, 0.30], showing
Regime 0 (N = 640), Regime 1 (N = 240, peaking near 0.38854 at s ≈ 0.112), and Regime 2
(Moser’s variance bound). (b) Near-symmetric zoom illustrating the clean handoff at s0 = 1/300
(0.3805818 → 0.3806040), the 2×-steeper V-cusp slope (α = 0.1505 vs. pure-Fourier ≈ 0.075), and
the independent extremizer trap |s(f ∗ )| < 0.0052 against the standing upper bound 0.380856.
1
1. Regime 0 (s ∈ [0, 300
]). The compressed certificate cert_regime0_N640.json.gz (499 KB,
P
N = 640, Q = Lscale = 1012 , µ = 10) satisfies νk ≥ 0, νk = 1, wj ≥ 0, and κ = 0.671859 · · · ≥
0 (post-quantization rational budget in Appendix A). By exact integer evaluation of (26)–(27),
both Se (321 × 321) and So (320 × 320) are strictly diagonally dominant in residual R (Table 2),
1
hence positive semidefinite by Lemma 6.1. By Theorem 3.3(i), for every s ∈ [0, 300
],

116917007003029901
− κs2
307200000000000000
8768603529287178319
19029
≥
= 0.3805817504 . . . >
.
23040000000000000000
50000

M (f ) ≥

Setting s = 0 directly establishes (5).
1 11
2. Regime 1 (s ∈ [ 300
, 50 ]). The compressed certificate cert_regime1_N240.json.gz (79 KB,
P
N = 240, Q = Lscale = 1012 , µ = 10) satisfies νk ≥ 0,
νk = 1, η0 = 0, |ηk | ≤ νk , wj ≥ 0,
3
κ > 0, γ ≥ 0, and α = 0.15047600 · · · > 20 . Both Se (121 × 121) and Ss (121 × 121) pass exact
integer Cholesky–Gershgorin verification (Table 2), so Theorem 3.3(ii) yields the concave
1 11
quadratic bound M (f ) ≥ q1 (s) := C0 + αs − κs2 . By Lemma 4.2, its minimum on [ 300
, 50 ] is
1
attained at the endpoints: q1 ( 300
) = 0.3806039815 . . . and q1 ( 11
)
=
0.3807078625
.
.
.
, both
50
strictly above 19029/50000.
1
625
2
3. Regime 2 (s ∈ [ 11
50 , 2 ]). Lemma 4.1 gives M (f ) ≥ 4274 >


19029
50000

2

, hence M (f ) > 0.3824 >

19029
50000 .

4. Airtight extremizer trap (Theorem 1.2(ii)). Note that q1 ( 11
50 ) = 0.3807079 < 0.38086, so
13
to prove |s(f )| < 2500 whenever M (f ) ≤ 0.38086 we switch from Regime 1 to Moser’s bound
43
13
43
1 11
slightly earlier, at strap,hi := 200
= 0.215. On [ 2500
, 200
] ⊂ [ 300
, 50 ], exact rational evaluation
13
43
gives q1 ( 2500 ) = 0.3808741717 · · · > 0.38086 and q1 ( 200 ) = 0.3814162698 · · · > 0.38086,
13
43 1
43
so Lemma 4.2 implies M (f ) > 0.38086 throughout [ 2500
, 200
]. On [ 200
, 2 ], Lemma 4.1

−1
43 2
5000
38086 2
2
gives M (f ) ≥ 8 − 24( 200 )
= 34453 = 0.1451252 · · · > 0.1450543396 = ( 100000
) , so
13
M (f ) > 0.38095 > 0.38086. Thus M (f ) ≤ 0.38086 =⇒ |s(f )| < 2500 .
Synthesizing all three intervals (formalized as three_regime_synthesis in Lean 4) completes the
proof.
13


6.3

Independent verification and scope of Lean 4.36.0 formalization

All computational and algebraic components are audited by two independent artifacts archived in
the sovereign AIRR deposit and companion repository:
1. AST-Audited Pure-Stdlib Zero-Float Python Verifier (scripts/verify_zero_float.
py). Using Python’s ast module, Suite S1_AST_AUDIT certifies that the verifier contains zero
floating-point literals, zero float() calls, and zero imports of numpy, scipy, math, cmath,
mpmath, sympy, or decimal. Suites S2–S5 verify both compressed certificates (including the
1
strap,hi = 43/200 check), Moser’s inequality, and the exact 12
structural identities in ≈ 5 s
(5/5 suites pass; 4/4 pytest tests pass):
MASTER_SHA256 = ee5ba887a9b6394515398c70eafe945261269dbbea09226ccca7106312458035.

2. Standalone Init-Only Lean 4.36.0 Formalization (lean/Erdos36BoxFiber.lean and
AuditAxioms.lean). With zero Mathlib dependencies and compiled with lean-DwarningAsError=
true [1], our Lean 4 library formalizes 36 finite-dimensional algebraic, PSD, and rationalcomparison theorems:
• arbitrary-dimension PSD certificates (cholesky_psd, gershgorin_diag_dom_psd, cholesky_
plus_gershgorin_psd);
• parity and fiber-slicing algebra (skew_quadratic_cancellation, parity_cross_cancellation,
zero_mean_shift_invariance, box_parity_sum_sq, schur_linear_quadratic_bound);
• continuum interval synthesis and rational bounds (concave_quadratic_endpoint_min, three_
regime_synthesis, moser_beats_world_record, beats_arr_038052, shatters_pure_fourier_
038054, fiber_constants_all_one_twelfth).
Running AuditAxioms.lean confirms zero sorryAx, zero Classical.choice, and zero compiler axioms (Lean.ofReduceBool / Lean.trustCompiler): every audited theorem depends
solely on [] or [propext,Quot.sound]. Scope: Lean 4 formalizes the finite-dimensional matrixpositivity, parity, Schur, concavity, and rational-arithmetic reductions; the continuous measuretheoretic steps (Lemma 2.1, Fubini’s theorem, fiber averaging, sawtooth Cauchy–Schwarz,
and integration by parts in Lemma 3.2) are established analytically in Sections 2–4, and the
321 × 321, 320 × 320, and 121 × 121 integer certificate checks are executed by the pure-stdlib
Python verifier.

7

Open Problems

Our results sharply delineate the remaining gap 0.38058 ≤ CErdős36 ≤ 0.380856 into two distinct
layers:
Open Problem 7.1 (Closing the Fiber-Slicing Overhang 0.380589 → 0.380629). The O(1/N )
gap between our N = 640 zero-error certificate (0.380589) and the continuous Box-Diagonal SDP
limit (0.38062914) arises entirely from the two boundary cells of h̃ = h ∗ b∆ . Can a higher-order
spline convolution (such as the cubic B-spline φ∆ = b∗4
∆ with exact boundary polynomial moments)
or an analytic Sturm–Liouville barrier on the saturated wings [x0 , 1] achieve O(1/N 2 ) convergence
and certify CErdős36 ≥ 0.38062 rigorously?
Open Problem 7.2 (Breaking the Continuous Box-SDP Ceiling 0.380629 → 0.380856). Since
Box-Diagonal SDP saturates at 0.38062914 and Boolean-Quadric triangle cuts add at most ∼ 10−6 ,
what is the simplest non-quadratic (degree-4 sum-of-squares or ternary-correlation) dual certificate
capable of breaking 0.38063 and approaching the upper bound 0.380856?
Open Problem 7.3 (Symmetry of Minimizers). Our Regime 1 certificate doubles the asymmetric
V-cusp slope at s = 0 to α > 0.15. Can a localized asymmetric box-fiber perturbation around
s = 0 prove unconditionally that α > 0 extends all the way down to s0 = 0, establishing that
every continuous minimizer f ∗ ∈ F satisfies s(f ∗ ) = 0 (and ultimately f ∗ (x) = f ∗ (−x) a.e.)?
14


References
[1] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming
language. In Automated Deduction – CADE 28, volume 12699 of Lecture Notes in Computer
Science, pages 625–635. Springer, 2021.
[2] Paul Erdős. Some remarks on number theory. Riveon Lematematika, 9:45–48, 1955.
[3] Lluís Eriksson. Breaking the 0.3805 barrier on Erdős’s minimum overlap problem via
two-certificate continuous Fourier–variance SOCP duality. AIRR Preprint ARR-20264NZ1ACQ0YH8J1AN1, https://airr.science/papers/ARR-2026-4NZ1ACQ0YH8J1AN1/,
2026.
[4] Bogdan Georgiev, Javier Gómez-Serrano, Terence Tao, and Adam Zsolt Wagner. Mathematical
exploration and discovery at scale. arXiv:2511.02864, 2025.
[5] Paul J. Goulart and Yuwen Chen. Clarabel: An interior-point solver for conic programs with
quadratic objectives. arXiv:2405.12762, 2024.
[6] Jan Kristian Haugland. Advances in the minimum overlap problem. Journal of Number
Theory, 58(1):71–78, 1996.
[7] Jan Kristian Haugland. The minimum overlap problem revisited. arXiv:1609.08000, 2016.
[8] Sungyoon Kim and Mert Pilanci. AI-assisted discovery of convex relaxations via dual agents.
In International Conference on Machine Learning (ICML), 2026.
[9] Leo Moser. On the minimal overlap problem of Erdős. Acta Arithmetica, 5(2):117–119, 1959.
[10] Stanisław Świerczkowski. On the intersection of a linear set with the translation of its
complement. Colloquium Mathematicum, 5:185–197, 1958.
[11] Ethan Patrick White. Erdős’ minimum overlap problem. arXiv:2201.05704, 2022.

A

Post-Quantization Exact Rational Budgets and Artifact Manifest

Because the two exact integer Cholesky certificates (cert_regime0_N640.json.gz, 499 KB, containing 321 × 321 and 320 × 320 lower-triangular 12-digit integer factors; cert_regime1_N240.json.gz,
79 KB, containing 121 × 121 even and Schur factors) cannot be printed verbatim in a short
manuscript, Table 3 records every derived post-quantization scalar term in Theorem 3.3 (already incorporating the +5 × 10−9 safety shift on wj and γ), and Table 4 lists the exact SHA256 digests of the archived verification artifacts bundled inside the sovereign AIRR deposit
(ARR-2026-3D19A5NXDF8BGVRP) and companion MIT repository.

15


Table 3: Post-quantization exact rational budget decomposition (Q = Lscale = 1012 , µ = 10, safety
shift δ = 5 × 10−9 already included in Wbox and γ).
Quantity

1
Regime 0 (N = 640, s ∈ [0, 300
])

1 11
Regime 1 (N = 240, s ∈ [ 300
, 50 ])

Constant term k=0 νk c̃k
Box multiplier cost Wbox (w)
Schur intercept γ
Sawtooth penalty κ∆2 /12
∆
Linear-fiber Lipschitz penalty 12
∥η∥1

0.3856534338
0.0050636715
0
0.0000005467
0

0.3856257667
0.0051437738
0.0001729690
0.0000038867
0.0001952798

Base intercept C0
Linear V-cusp slope α
Quadratic curvature κ

0.3805892155
0
0.671859

0.3801098573
0.15047600
0.67162636

0.3805892155 (s = 0)
1
0.3805817504 (s = 300
)
—

1
0.3806039815 (s = 300
)
11
0.3807078625 (s = 50 )
0.3808741717, 0.3814162698

PN

Lower bound at slo
Lower bound at shi
13
43
Trap check at s = 2500
, 200

Table 4: Cryptographic SHA-256 digests of the archived exact-Q certificates, verifier, and
Lean 4.36.0 formalization.
Archived File

SHA-256 Digest

data/cert_regime0_N640.json.gz
data/cert_regime1_N240.json.gz
scripts/verify_zero_float.py
lean/Erdos36BoxFiber.lean
MASTER_SHA256 (verification_summary.json)

5c5b3fdfdb68185cb943e1048d504113d4e4cab426958f315a1a88a58653c501
49b08cba419f512748a0015ac6a68a721d48adbe86ffca0ecd8eac1af48ef4dc
03c067f12f5cb12f5fedd5569e2c51194648194cc157bc83c33609f267e05e94
858a752f8b7841762ce983312d5bd76d061b63de2c14e1080c2614fb9388e6af
ee5ba887a9b6394515398c70eafe945261269dbbea09226ccca7106312458035

16
