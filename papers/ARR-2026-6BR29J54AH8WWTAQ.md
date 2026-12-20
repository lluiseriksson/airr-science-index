# A Two-Domain Pinned-Phase Semidefinite Duality Bound for Finite Additive 2-Bases (Erdos Problem #791)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6BR29J54AH8WWTAQ/](https://airr.science/papers/ARR-2026-6BR29J54AH8WWTAQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6BR29J54AH8WWTAQ/ARR-2026-6BR29J54AH8WWTAQ-v1.pdf](https://airr.science/papers/ARR-2026-6BR29J54AH8WWTAQ/ARR-2026-6BR29J54AH8WWTAQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6BR29J54AH8WWTAQ` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Combinatorics, Optimization and Control
- **Keywords:** Erdos Problem 791, finite additive 2-bases, Rohrbach problem, autoconvolution, semidefinite duality, sum of squares, interval arithmetic, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.93/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266br29j54ah8wwtaq.v1](https://n2t.net/ark:/77985/a1arr20266br29j54ah8wwtaq.v1)

## How to Cite

> Lluis Eriksson (2026). A Two-Domain Pinned-Phase Semidefinite Duality Bound for Finite Additive 2-Bases (Erdos Problem #791). AIRR.SCIENCE, ARR-2026-6BR29J54AH8WWTAQ (v1). https://airr.science/papers/ARR-2026-6BR29J54AH8WWTAQ/

```bibtex
@article{arr_2026_6br29j54ah8wwtaq,
  author  = {Lluis Eriksson},
  title   = {{A Two-Domain Pinned-Phase Semidefinite Duality Bound for Finite Additive 2-Bases (Erdos Problem #791)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6BR29J54AH8WWTAQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-6BR29J54AH8WWTAQ/},
}
```

## Abstract

Let g(n) denote the minimum cardinality of a finite additive 2-basis A subset N_0 satisfying {0,1,...,n-1} subset A + A, and let n(2,k) denote the maximum range n covered by a k-element 2-basis. Determining the asymptotic constant alpha:= limsup_{k->inf} n(2,k)/k^2 = (liminf_{n->inf} g(n)^2/n)^(-1) is Erdos Problem #791, introduced by Rohrbach in 1937. We prove the new upper bound limsup_{k->inf} n(2,k)/k^2 <= 227/500 = 0.4540, equivalently liminf_{n->inf} g(n)^2/n >= 500/227 approx 2.202643, improving Gang Yu's published bound 0.4585 (J. Number Theory 2015; g(n)^2/n >= 2.181025) and Sultan M. Alzahrani's subsequent thesis bound 0.45504 (Kent State University, 2016; g(n)^2/n >= 2.197609). Our proof reduces finite 2-bases to Borel probability measures mu in P([0,1]) satisfying mu * mu = c Leb|_{[0,1]} + r_0 + r_1 (c = 2 alpha, eps = 1 - c), with an atomic-safe split into r_0 on closed [0,1] (mass (1-theta)eps) and r_1 on half-open (1,2] (mass theta eps). Three innovations overcome previous barriers: (i) a free nonnegative piecewise-linear dual weight w_0(t) >= 0 on [0,1] that smooths the x+y=1 jump; (ii) exact two-domain Fourier Minkowski-hull outer polygons paired with purely algebraic parabola-tangent sum-of-squares phase pinning (requiring zero complex analysis); and (iii) spectral cutting-plane rank-1 positive-semidefinite kernels sum_r sigma_r f_r(x) f_r(y) (sigma_r >= 0) that exclude non-product dual measures. Across 12 contiguous rational slices partitioning theta in [0,1], all continuum inequalities are certified by an AST-audited zero-float exact-Q verifier (S = 10^12 scaled-integer interval arithmetic on dyadic right triangles aligned with every knot), independently cross-checked by an adversarial test suite, while all 44 finite-support algebraic, moment, sum-of-squares, pinning, duality, and partition lemmas are formalized constructively in Lean 4.36.0 (Init-only, zero sorry, zero Classical.choice).

## Full Text

AIRR.SCIENCE · ARR-2026-6BR29J54AH8WWTAQ v1 [math.NT] 13 Dec 2026

A Two-Domain Pinned-Phase Semidefinite Duality
Bound
for Finite Additive 2-Bases (Erdős Problem #791)
Lluis Eriksson
December 2026

Abstract
Let g(n) denote the minimum cardinality of a finite additive 2-basis A ⊆ N0 satisfying {0, 1, . . . , n − 1} ⊆ A + A, and let n(2, k) denote the maximum range n covered by
a k-element 2-basis. Determining the asymptotic constant α := lim supk→∞ n(2, k)/k 2 =
(lim inf n→∞ g(n)2 /n)−1 is Erdős Problem #791, introduced by Rohrbach in 1937. We prove the
new upper bound
lim sup
k→∞

227
n(2, k)
≤
= 0.4540,
k2
500

equivalently

g(n)2
500
≥
≈ 2.202643,
n→∞
n
227

lim inf

improving Gang Yu’s published bound 0.4585 (J. Number Theory 2015; g(n)2 /n ≥ 2.181025) and
Sultan M. Alzahrani’s subsequent thesis bound 0.45504 (Kent State University, 2016; g(n)2 /n ≥
2.197609).
Our proof reduces finite 2-bases to Borel probability measures µ ∈ P([0, 1]) satisfying µ ∗ µ =
c Leb|[0,1] + r0 + r1 (c = 2α, ε = 1 − c), with an atomic-safe split into r0 on closed [0, 1] (mass
(1 − θ)ε) and r1 on half-open (1, 2] (mass θε). Three innovations overcome previous barriers:
(i) a free nonnegative piecewise-linear dual weight w0 (t) ≥ 0 on [0, 1] that smooths the x + y = 1
jump; (ii) exact two-domain Fourier Minkowski-hull outer polygons paired with purely algebraic
parabola-tangent sum-of-squares phase pinning (requiring
P zero complex analysis); and (iii) spectral
cutting-plane rank-1 positive-semidefinite kernels r σr fr (x)fr (y) (σr ≥ 0) that exclude nonproduct dual measures. Across 12 contiguous rational slices partitioning θ ∈ [0, 1], all continuum
inequalities are certified by an AST-audited zero-float exact-Q verifier (S = 1012 scaled-integer
interval arithmetic on dyadic right triangles aligned with every knot), independently cross-checked
by an adversarial test suite, while all 44 finite-support algebraic, moment, sum-of-squares, pinning,
duality, and partition lemmas are formalized constructively in Lean 4.36.0 (Init-only, zero sorry,
zero Classical.choice); the weak-∗ continuum limit and transcendental interval verification lie
outside the Lean kernel and are documented in full here and in Appendix A.

1

Introduction and Historical Context

A finite set A ⊆ N0 := {0, 1, 2, . . . } is a finite additive 2-basis (also called a restricted or extremal
additive 2-basis) for {0, 1, . . . , n − 1} if every integer m ∈ {0, 1, . . . , n − 1} can be expressed as
m = a + b with a, b ∈ A (repetitions allowed). Define

g(n) := min |A| : A ⊆ N0 , {0, 1, . . . , n − 1} ⊆ A + A ,

n(2, k) := max n ∈ N : ∃ A ⊆ N0 , |A| = k, {0, 1, . . . , n − 1} ⊆ A + A .
Since elements ≥ n cannot participate in any sum a + b ≤ n − 1, any k-element basis A covering
{0, . . . , n−1} can be replaced by A′ := A∩{0, . . . , n−1} (with |A′ | ≤ k and {0, . . . , n−1} ⊆ A′ +A′ );
for an extremal basis realizing n = n(2, k), necessarily A ⊆ {0, . . . , n − 1} because n(2, k) is strictly
increasing in k (for any basis A′ of {0, . . . , n − 1} with A′ ⊆ {0, . . . , n − 1}, we have n ∈
/ A′
′
′
and 0 ∈ A , so adjoining n strictly increases |A | by 1 and covers n = 0 + n). The elementary
1


Table 1: 89-year progression of upper bounds on α = lim supk→∞ n(2, k)/k 2 (and equivalent lower
bounds on g(n)2 /n = 1/α) for Erdős Problem #791.
Reference

Year

Upper bound on α

Lower bound on g(n)2 /n

Trivial counting
Rohrbach [1]
Moser [2]
Riddell [3]
Moser–Pounder–Riddell [4]
Klotz [5]
Güntürk–Nathanson [7]
Yu [8]
Yu [9] (J. Number Theory)
Alzahrani [10] (M.S. thesis under Yu)

—
1937
1960
1960
1969
1969
2006
2009
2015
2016

1/2 = 0.500000
0.4992
0.4903
0.4867
0.4847
0.4802
0.4789
0.46972
0.4585
0.45504

2.000000
2.003205
2.039568
2.054654
2.063132
2.082466
2.088119
2.128928
2.181025
2.197609

This work (exact rational)

2026

227/500 = 0.454000

500/227 ≈ 2.202643


1
counting inequality k+1
≥ n gives n(2, k)/k 2 ≤ 12 + 2k
, so lim supk→∞ n(2, k)/k 2 ≤ 12 (equivalently
2
2
lim inf n→∞ g(n) /n ≥ 2). In 1937, Hans Rohrbach [1] proved the first nontrivial improvement,
establishing that the asymptotic extremal ratio
α := lim sup
k→∞


n(2, k)
g(n)2 −1
=
lim
inf
n→∞
k2
n

satisfies α ≤ 0.4992, and asked for its exact value. This problem is recorded as Erdős Problem
#791 [12]. Over nearly nine decades, successive upper bounds have been obtained by Moser [2],
Riddell [3], Moser–Pounder–Riddell [4], Klotz [5], Güntürk–Nathanson [7], Gang Yu [8, 9], and Sultan
M. Alzahrani [10] (see Table 1). On the constructive side, Mrose [6] achieved lim inf k→∞ n(2, k)/k 2 ≥
2/7 ≈ 0.285714, improved by Kohonen [11] to 85/294 ≈ 0.289116 (g(n)2 /n ≤ 294/85 ≈ 3.458824).
Theorem 1.1 (Main Theorem). Every sequence of finite additive 2-bases satisfies
lim sup
k→∞

n(2, k)
227
≤
= 0.4540,
2
k
500

equivalently

g(n)2
500
≥
= 2.20264317 . . .
n→∞
n
227

lim inf

More generally, no Borel probability measure µ ∈ P([0, 1]) satisfies the continuous autoconvolution
domination (µ ∗ µ)(E) ≥ 227
250 Leb(E) for all Borel sets E ⊆ [0, 1].
Note that Theorem 1.1 reduces Gang Yu’s standing peer-reviewed bound 0.4585 [9] by 9/2000 =
0.0045 (raising the lower bound on g(n)2 /n by +0.02162) and improves Alzahrani’s thesis bound
0.45504 [10] by 13/12500 = 0.00104 (raising g(n)2 /n by +0.00503). Figure 1 displays the historical
trajectory alongside an empirical ablation of our four dual-relaxation components obtained by
running the cutting-plane solver of Section 4 with each component enabled sequentially: (1) base
Fourier + moment linear constraints alone stall near 0.4848; (2) introducing the nonnegative dyadic
hat weight w0 (t) ≥ 0 lowers the feasible bound to 0.4720; (3) splitting r into r0 |[0,1] + r1 |(1,2] across
θ-slices with two-domain Fourier hulls lowers it to 0.4658; and (4) adding rank-1 PSD cutting planes
drives the certified bound to 227/500 = 0.4540.

2

Discrete-to-Continuous Measure Reduction and Atomic Safety

We begin with a complete, self-contained reduction from discrete additive 2-bases to continuous
autoconvolution inequalities on [0, 1], paying explicit attention to boundary atoms at t = 1.

2


Figure 1: (a) 89-year record progression on Erdős Problem #791 from Rohrbach (1937) to α ≤
227/500 = 0.4540. (b) Ablation progression showing how each component of our dual relaxation
tightens the bound produced by the cutting-plane solver.
Theorem 2.1 (Weak-∗ Limit Decomposition). Suppose α0 := lim supk→∞ n(2, k)/k 2 ∈ (0, 1/2]
(where α0 ≤ 1/2 by the trivial counting bound of Section 1). Then for every c ∈ (0, 2α0 ] there exists
a Borel probability measure µ ∈ P([0, 1]) which, for this fixed (µ, c), admits a unique decomposition
µ ∗ µ = c Leb|[0,1] + r0 + r1 ,

(1)

where r0 is a finite nonnegative Borel measure supported on the closed interval [0, 1], r1 is a finite
nonnegative Borel measure supported on the half-open interval (1, 2], and with ε := 1 − c ∈ [0, 1),
there exists θ ∈ [0, 1] such that
ε0 := r0 ([0, 1]) = (1 − θ)ε,

ε1 := r1 ((1, 2]) = θε.

Proof. Choose a sequence of extremal finite additive 2-bases Aj realizing nj = n(2, kj ) with kj :=
|Aj | → ∞ and nj /kj2 → α0 . As noted in Section 1, extremality ensures Aj ⊆ {0, 1, . . . , nj − 1}
(indeed, even for any non-extremal sequence, replacing Aj by A′j := Aj ∩ {0, . . . , nj − 1} gives
|A′j | ≤ kj and nj /|A′j |2 ≥ nj /kj2 , forcing |A′j |/kj → 1 along a maximizing sequence). For each j,
P
define the empirical probability measure µj := k1j a∈Aj δa/nj ∈ P([0, 1]). Its autoconvolution is
µj ∗ µj =

2nj −2
1 X
rj (m) δm/nj ,
kj2 m=0

where rj (m) := #{(a, b) ∈ A2j : a + b = m}.

For every m ∈ {0, 1, . . . , nj − 1}, the basis property yields rj (m) ≥ 1. Moreover, if m is not of the
diagonal form 2a with a ∈ Aj , then any pair (a, b) ∈ A2j with a + b = m satisfies a ̸= b, so (a, b)
and (b, a) are distinct ordered representations and hence rj (m) ≥ 2. Since there are at most kj
diagonal integers 2a (a ∈ Aj ), letting Dj := {m ∈ {0, . . . , nj − 1} : rj (m) = 1} we have |Dj | ≤ kj
and rj (m) ≥ 2 − 1Dj (m) for every 0 ≤ m < nj .
By Banach–Alaoglu compactness of P([0, 1]) in the weak-∗ topology (equivalently Prokhorov’s
theorem), passing to a subsequence we obtain µ ∈ P([0, 1]) with µj ⇀∗ µ. Because (x, y) 7→ φ(x + y)
is continuous on [0, 1]2 for every φ ∈ C([0, 2]), the product measures converge weakly µj ⊗µj ⇀∗ µ⊗µ,
and therefore µj ∗ µj ⇀∗ µ ∗ µ in P([0, 2]).

3


Now let φ ∈ C([0, 2]) be nonnegative everywhere with ∥φ∥∞ := sup[0,2] φ. Then
 
nj −1

1 X
m
φ d(µj ∗ µj ) ≥ 2
2 − 1Dj (m) φ
n
kj m=0
j
[0,2]

nj −1 
2nj 1 X
m
∥φ∥∞
φ
−
.
≥ 2 ·
nj
kj
k j nj

Z

m=0

1 Pnj −1

R1
Taking j → ∞, we have 2nj /kj2 → 2α0 , nj m=0 φ(m/nj ) → 0 φ(t) dt by Riemann integrability of
φ, and ∥φ∥∞ /kj → 0. Consequently,
Z
Z 1
Z 1
φ d(µ ∗ µ) ≥ 2α0
φ(t) dt ≥ c
φ(t) dt
[0,2]

0

0

for every nonnegative φ ∈ C([0, 2]) and every c ∈ (0, 2α0 ]. By the Riesz–Markov representation
theorem (or Urysohn approximation of open sets and outer regularity of finite Borel measures on [0, 2]),
the signed Borel measure r := µ ∗ µ − c Leb|[0,1] is nonnegative on all Borel subsets of [0, 2], with total
mass r([0, 2]) = 1 − c = ε ∈ [0, 1). Defining r0 (E) := r(E ∩ [0, 1]) and r1 (E) := r(E ∩ (1, 2]) gives the
unique decomposition (1) for this (µ, c). Since r0 ([0, 1])+r1 ((1, 2]) = ε, setting θ := r1 ((1, 2])/ε ∈ [0, 1]
(or θ = 0 if ε = 0) completes the proof.
Remark 2.2 (Atomic Boundary Safety at t = 1). Assigning any possible atom of µ ∗ µ at t = 1
to r0 (closed [0, 1]) rather than r1 (half-open (1, 2]) is essential for unconditional rigor. Under this
convention:
1. For every Borel measurable function g on [0, 1]2 bounded by cin − w0 (x + y) when x + y ≤ 1
(with w0 ≥ 0 on [0, 1]) and by cin + dco when x + y > 1, the exact product integral satisfies
ZZ
Z 1
Z
Z 1
g d(µ⊗µ) ≤ cin +dco ε1 −c
w0 (t) dt−
w0 (t) dr0 (t) ≤ cin +dco ε1 −c
w0 (t) dt.
[0,1]2

0

[0,1]

0

R
R
2. Every continuous function D(t) on [0, 2] satisfies [0,1] D dr0 ≥ ε0 min[0,1] D and (1,2] D dr1 ≥
ε1 min[1,2] D, because (1, 2] ⊆ [1, 2].
R
R
3. Similarly, (1,2] eiut dr1 (t) ∈ ε1 conv({eiut : t ∈ [1, 2]}), and (1,2] e−st dr1 (t) ∈ [ε1 e−2s , ε1 e−s ] for
every s > 0.
Thus no regularity or atomlessness assumption on µ is ever needed.
We now collect the elementary structural inequalities satisfied by any µ ∈ P([0, 1]) obeying (1)
with θ ∈ [θlo , θhi ]. Set
ε0,lo := (1 − θhi )ε,

ε0,hi := (1 − θlo )ε,

ε1,lo := θlo ε,

ε1,hi := θhi ε.

Proposition 2.3 (Moments, Dyadic Ramps, and Two-Domain Laplace Bounds). Let X, Y ∼ µ be
i.i.d. random variables obeying (1) with θ ∈ [θlo , θhi ], and let F (x) := µ([0, x]) be the right-continuous
cumulative distribution function. Then:
1. Linear and quadratic moments: E1 := E[X + Y ] satisfies
E1,lo :=

c
c
+ ε1,lo ≤ E1 ≤ + ε0,hi + 2ε1,hi =: E1,hi ,
2
2

and since E[X 2 + Y 2 ] = E[(X + Y )2 ] − 21 E12 ,
E2,lo :=

c
1 2
c
1 2
+ ε1,lo − E1,hi
≤ E[X 2 + Y 2 ] ≤ + ε0,hi + 4ε1,hi − E1,lo
=: E2,hi .
3
2
3
2

(One could further sharpen ε0,hi + 2ε1,hi to ε + ε1,hi via ε0 + ε1 = ε; the conservative decoupled
bounds above are valid and match our verifier.)
4


2. CDF, tail, and dyadic ramps: For all x ∈ [0, 1], F (x)2 ≥ (µ ∗ µ)([0, x]) ≥ cx, and
(1 − F (1/2))2 ≤ (µ ∗ µ)((1, 2]) = ε1 ≤ ε1,hi , whence

√
√
F (x) ≥ Flb (x) := max cx, 1x≥1/2 (1 − ε1,hi ) .
Consequently, for every ramp ϕτ (x) := max(0, 1 − x/τ ) with τ ∈ (0, 1],
Z
Z
1 τ
1 τ
F (x) dx ≥
Flb (x) dx =: Rlb (τ ).
E[ϕτ (X)] =
τ 0
τ 0
3. Two-domain Laplace transform: For every s > 0, L(s) := E[e−sX ] ∈ (0, 1] satisfies
L(s)2 = E[e−s(X+Y ) ] and therefore Lmin (s) ≤ L(s) ≤ Lmax (s), where
r
c(1 − e−s )
Lmin (s) :=
+ e−s ε0,lo + e−2s ε1,hi ,
s
!
r
c(1 − e−s )
Lmax (s) := min 1,
+ ε0,hi + e−s ε1,lo .
s
R
R
Proof. (1) Integrating t and t2 against (1) gives E1 = 2c + [0,1] t dr0 + (1,2] t dr1 ∈ [ 2c + ε1 , 2c + ε0 + 2ε1 ]
and E[(X + Y )2 ] ∈ [ 3c + ε1 , 3c + ε0 + 4ε1 ]. Using ε0 ∈ [ε0,lo , ε0,hi ], ε1 ∈ [ε1,lo , ε1,hi ], and the identity
E[(X + Y )2 ] = E[X 2 + Y 2 ] + 2E[X]2 = E[X 2 + Y 2 ] + 21 E12 yields the bounds.
(2) Because X, Y ≥ 0, the event {X + Y ≤ x} is contained in {X ≤ x, Y ≤ x}, giving
F (x)2 ≥ (µ∗µ)([0, x]) ≥ cx. Similarly, {X > 12 , Y > 12 } ⊆ {X +Y > 1} gives (1−F ( 12 ))2 ≤ ε1 ≤ ε1,hi ,
√
and monotonicity of F implies F (x) ≥ F ( 12 ) ≥ 1 − ε1,hi for all x ≥ 12 . By Tonelli’s theorem,
 Z τ

Z
Z
Z
Z

1
1 τ
1 τ
x
dµ(x) =
1x≤t dt dµ(x) =
F (t) dt ≥
Flb (t) dt.
max 0, 1 −
τ
τ 0
τ 0
[0,1] τ 0
[0,1]
R
R
(3) Since e−st is decreasing, [0,1] e−st dr0 + (1,2] e−st dr1 is bounded below by e−s ε0 + e−2s ε1 =
e−s ε−(e−s −e−2s )ε1 ≥ e−s ε0,lo +e−2s ε1,hi (minimized at θ = θhi ) and bounded above by ε0 +e−s ε1 =
R1
ε − (1 − e−s )ε1 ≤ ε0,hi + e−s ε1,lo (maximized at θ = θlo ). Adding 0 ce−st dt = c(1 − e−s )/s and
taking square roots yields the claim.

3

Two-Domain Fourier Minkowski Hull and Algebraic ParabolaTangent SOS Pinning

R2
A central limitation of earlier Fourier arguments [7, 8, 9] is that µ̂(u)2 = 0 eiut d(µ ∗ µ)(t) leaves
the phase of µ̂(u) = C(u) + iS(u) entangled with the unknown residual measure r. By splitting
r = r0 |[0,1] + r1 |(1,2] across slices θ ∈ [θlo , θhi ], we localize z := µ̂(u)2 inside a sharp two-domain
Minkowski sum, and then extract tight rational bounds on C(u), S(u), |w|2 using purely algebraic
sum-of-squares identities.
R1
R1
Let u > 0, C := 0 cos(ux) dµ(x), S := 0 sin(ux) dµ(x), and w := C + iS = µ̂(u). Then
z := w2 = a + ib = c Iu + (1 − θ)ε z0 + θε z1 ,
(2)
R
1
u
where a = C 2 − S 2 , b = 2CS, Iu := 0 eiut dt = sinu u + i 1−cos
, z0 ∈ conv(Γ(0, u)), and z1 ∈
u
iϕ
conv(Γ(u, 2u)) with circular arcs Γ(α0 , α1 ) := {e : ϕ ∈ [α0 , α1 ]}.
Lemma 3.1 (Exact Rational Outer Polygon for the Two-Domain Minkowski Hull). For any
arc Γ(α0 , α1 ) partitioned into sub-arcs [βj , βj+1 ] of length δj < π/2, every point of Γ(α0 , α1 ) lies
in the convex hull of the endpoints {eiβj } together with the tangent intersections T (βj , βj+1 ) :=
sec(δj /2) ei(βj +βj+1 )/2 . Consequently, if V0 , V1 are finite sets with Γ(0, u) ⊆ conv(V0 ) and Γ(u, 2u) ⊆
conv(V1 ), and if for each exact direction dk = (pk , qk ) ∈ Z2 we set


hk ≥
max
dk · (cIu ) + (1 − θ)ε max (dk · v0 ) + θε max (dk · v1 ) ,
v0 ∈V0

θ∈{θlo ,θhi }

5

v1 ∈V1


then every z = (a,
(2) with θ ∈ [θlo , θhi ] lies inside the finite rational convex polygon
T b) of the form
2 : p a + q b ≤ h } = conv(Q , . . . , Q ).
P := [−2, 2]2 ∩ N
{(a,
b)
∈
R
1
m
k
k
k
k=1
Proof. For a sub-arc [−δ/2, δ/2] (δ < π/2), every ϕ ∈ [−δ/2, δ/2] satisfies cos ϕ ≥ cos(δ/2)
and cos(ϕ ∓ δ/2) ≤ 1, which are precisely the three half-plane inequalities defining the triangle conv{e−iδ/2 , eiδ/2 , (sec(δ/2), 0)}; rotating by (βj + βj+1 )/2 proves Γ(α0 , α1 ) ⊆ conv(V ). For any
fixed dk ∈ Z2 , the functional (θ, z0 , z1 ) 7→ dk · (cIu + (1 − θ)εz0 + θεz1 ) is affine in each variable
separately, so its maximum over [θlo , θhi ] × conv(V0 ) × conv(V1 ) is attained on {θlo , θhi } × V0 × V1
and is bounded above by hk . Since |z| ≤ 1 =⇒ z ∈ [−2, 2]2 , intersecting sequentially with the N
half-planes pk a + qk b ≤ hk preserves containment of all valid z by induction.
Lemma 3.2 (Algebraic Parabola-Tangent SOS Pinning). Let C, S, a, b ∈ R satisfy a = C 2 − S 2 and
b = 2CS, and let M > 0 and b0 ∈ R. Then the following exact algebraic identities hold:
4M 2 a + b2 − 4M 4 = 4(C 2 − M 2 )(M 2 + S 2 ),

(3)

−4M 2 a + b2 − 4M 4 = 4(S 2 − M 2 )(M 2 + C 2 ),
2

2

2

2

2

2

2

2

4(C − M )(M + S ) =
4(S − M )(M + C ) =

2

4

(4)

4M a + 2b0 b − 4M − b20 + (b − b0 )2 ,

−4M 2 a + 2b0 b − 4M 4 − b20 + (b − b0 )2 .


(5)
(6)

Consequently, for any convex polygon P = conv(Q1 , . . . , Qm ) containing (a, b) with vertices Qj =
(aj , bj ):
√
1. Modulus bounds: For any U2 ≥ 0, C 2 + S 2 = a2 + b2 ≤ U2 whenever a2j + b2j ≤ U22 for all
j; and for any L2 ≥ 0, C 2 + S 2 ≥ L2 whenever there exists (dx , dy ) with d2x + d2y ≤ 1 such that
dx aj + dy bj ≥ L2 for all j.
2. Upper pinning: If 4M 2 aj + b2j ≤ 4M 4 for all j, then |C| ≤ M . If −4M 2 aj + b2j ≤ 4M 4 for
all j, then |S| ≤ M .
3. Lower pinning (strictly for u ∈ (0, π], where S ≥ 0 automatically):
 If bj > 0 and 4M 2 aj + 2b0 bj ≥ 4M 4 + b20 for all j, then C ≥ M .
 If bj < 0 and 4M 2 aj + 2b0 bj ≥ 4M 4 + b20 for all j, then C ≤ −M .
 If −4M 2 aj + 2b0 bj ≥ 4M 4 + b20 for all j, then S ≥ M .

Proof. Substituting a = C 2 − S 2 and b = 2CS into the left-hand side of (3) gives
4M 2 C 2 − 4M 2 S 2 + 4C 2 S 2 − 4M 4 = 4(C 2 − M 2 )(M 2 + S 2 ).
Replacing (C, S, a) by (S, C, −a) gives (4). Writing b2 = 2b0 b − b20 + (b − b0 )2 gives (5)–(6).
For (1), (a, b) 7→ a2 + b2 is convex on P , so its maximum is attained at a vertex Qj , while
2
a + b2 = (C 2 + S 2 )2 and U2 ≥ 0 gives C 2 + S 2 ≤ U2q
; for the lower bound, linearity of dx a + dy b on
√
P and Cauchy–Schwarz give C 2 + S 2 = a2 + b2 ≥ (d2x + d2y )(a2 + b2 ) ≥ dx a + dy b ≥ L2 . For (2),
(a, b) 7→ ±4M 2 a + b2 is convex on P , so checking the vertex inequalities implies ±4M 2 a + b2 ≤ 4M 4
throughout P ; dividing (3)–(4) by 4(M 2 + S 2 ) > 0 or 4(M 2 + C 2 ) > 0 yields C 2 ≤ M 2 or S 2 ≤ M 2 .
For (3), the tangent expressions ±4M 2 a + 2b0 b are linear on P , so checking them at the vertices Qj
makes the parenthesized terms in (5)–(6) nonnegative on P , and adding (b − b0 )2 ≥ 0 forces C 2 ≥ M 2
or S 2 ≥ M 2 . When u ∈ (0, π], sin(ux) ≥ 0 on [0, 1] implies S ≥ 0, so S 2 ≥ M 2 =⇒ S ≥ M ;
moreover, if bj > 0 for all j then b > 0 on P , so 2CS = b > 0 forces C > 0 and hence C ≥ M (and
symmetrically b < 0 =⇒ C ≤ −M ).
Notice that every single assertion of Lemma 3.2 is purely algebraic (requiring no branch cuts or
√
continuity of ·) and is formally proved in our Lean 4.36.0 development (parabola real identity
through modulus lower from projection).
6


4

Master Dual Inequality and Rank-1 PSD Cutting Planes

To refute the existence of a measure µ ∈ P([0, 1]) obeying (1) for c = 227/250 (ε = 23/250) on a
slice θ ∈ [θlo , θhi ], we construct an explicit symmetric kernel H : [0, 1]2 → R partitioned into three
disjoint additive groups:
H(x, y) = Hmarg (x, y) + Ddiag (x + y) + HPSD (x, y),

(7)

where
2

2

Hmarg (x, y) := c0 + aS (x + y) + aX 2 (x + y ) +

16
X


ρk ϕk/16 (x) + ϕk/16 (y)

k=1

X

+

−sx

λs e

−sy

+e


s∈{1,2,4,8}

+

X


αu cos(ux) + cos(uy) + βu sin(ux) + sin(uy) + γu cos(u(x − y)) , (8)

u∈U

Ddiag (t) := aS 2 t2 +

X

ηs e−st +

s∈{1,2,4,8}

HPSD (x, y) :=

R
X

X


δu cos(ut) + ζu sin(ut) ,

(9)

u∈U

σr fr (x) fr (y).

(10)

r=1
⊤
Here U := { mπ
4 : m ∈ {1, 2, 3, 4, 6, 8, 10, 12, 16, 20, 24, 32}}, ρk ≥ 0, σr ≥ 0, and each fr (x) = vr Ψ(x)
is a rational linear combination of the 19-dimensional smooth basis
⊤
Ψ(x) := 1, x, x2 , cos(πx), sin(πx), . . . , cos(8πx), sin(8πx) .

P
We pair H with a nonnegative piecewise-linear weight w0 (t) = 16
j=0 wj Λj (t) on [0, 1], where wj ≥ 0
and Λj (t) := max(0, 1 − 16|t − j/16|) are the 17 dyadic hat functions, and define the two-domain
target
(
cin − w0 (x + y), x + y ≤ 1,
target(x, y) :=
(11)
cin + dco ,
x + y > 1.
For any scalar coefficient κ ∈ R and certified interval [a, b], write the exact sign-aware lower
bound
(
κa, κ ≥ 0,
ℓ(κ; a, b) := min(κa, κb) =
κb, κ < 0.
Theorem 4.1 (Master Dual Contradiction). Fix c = 1 − ε ∈ (0, 1) and a slice [θlo , θhi ] ⊆ [0, 1].
Suppose H, w0 , cin , dco are as in (7)–(11) (with ρk ≥ 0, σr ≥ 0, wj ≥ 0), and suppose certified
constants D0,min , D1,min , vH ∈ R and certified Fourier boxes [Cmin (u), Cmax (u)], [Smin (u), Smax (u)],
[L2 (u), U2 (u)] from Lemma 3.2 satisfy:
1. Ddiag (t) ≥ D0,min for all t ∈ [0, 1], and Ddiag (t) ≥ D1,min for all t ∈ [1, 2];
2. H(x, y) ≤ target(x, y) + vH for all (x, y) ∈ [0, 1]2 .
Define the exact term-by-term lower bound LB(H) := LBmarg + LBdiag (in which every summand

7


of (7) appears strictly once) by
LBmarg := c0 + ℓ(aS ; E1,lo , E1,hi ) + ℓ(aX 2 ; E2,lo , E2,hi ) + 2

16
X

ρk Rlb (k/16)

k=1

X

+2

ℓ λs ; Lmin (s), Lmax (s)


s∈{1,2,4,8}

+

X


2 ℓ αu ; Cmin (u), Cmax (u) + 2 ℓ βu ; Smin (u), Smax (u) + ℓ γu ; L2 (u), U2 (u) ,

u∈U

(12)
Z 1
LBdiag := c

Ddiag (t) dt + ℓ(D0,min ; ε0,lo , ε0,hi ) + ℓ(D1,min ; ε1,lo , ε1,hi ),

(13)

0

and define the exact upper bound
Z 1
UB(H) := cin + max(dco ε1,lo , dco ε1,hi ) − c

w0 (t) dt.
0

If LB(H) − UB(H) > vH , then no measure µ ∈ P([0, 1]) satisfies (1) with θ ∈ [θlo , θhi ].
Proof. Suppose such a measure µ existed and let X, Y ∼ µ be i.i.d. By the disjoint decomposition (7),
E[H(X, Y )] = E[Hmarg (X, Y )] + E[Ddiag (X + Y )] + E[HPSD (X, Y )].
 Every term in Hmarg is bounded below by its corresponding term in (12) via Proposition 2.3,
Lemma 3.2, and E[cos(u(X − Y ))] = C(u)2 + S(u)2 ∈ [L2 (u), U2 (u)], giving E[Hmarg (X, Y )] ≥
LBmarg .
 Integrating Ddiag (t) against µ ∗ µ = c Leb|[0,1] + r0 + r1 and invoking Remark 2.2(2) yields
Z 1
E[Ddiag (X + Y )] ≥ c
Ddiag (t) dt + D0,min ε0 + D1,min ε1 ≥ LBdiag .
0

In particular, the sum-domain terms aS 2 (X + Y )2 and ηs e−s(X+Y ) appear solely in Ddiag and
are never double-counted in LBmarg .
P
2
 Since σr ≥ 0 for every r, E[HPSD (X, Y )] = R
r=1 σr E[fr (X)] ≥ 0.
Summing gives E[H(X, Y )] ≥ LB(H). On the other hand, integrating H(x, y) ≤ target(x, y) + vH
against µ ⊗ µ and invoking Remark 2.2(1) gives
Z 1
Z
E[H(X, Y )] ≤ cin + dco ε1 − c
w0 (t) dt −
w0 dr0 + vH ≤ UB(H) + vH ,
0

[0,1]

since w0 ≥ 0 and r0 ≥ 0. Combining these yields LB(H) ≤ E[H(X, Y )] ≤ UB(H) + vH , contradicting
LB(H) − UB(H) > vH .
Why rank-1 PSD cutting planes break the 0.4658 wall. Without HPSD , linear programming
over H(x, y) ≤ target(x, y) dualizes to optimizing over arbitrary symmetric probability measures
Π ∈ P([0, 1]2 ) (not necessarily product measures µ ⊗ µ) whose pushforward under (x, y) 7→ x + y
matches (1) and whose marginals satisfy the moment, ramp, Laplace, and Fourier-box constraints.
Around α ≈ 0.4658, non-product dual measures Π carrying off-diagonal anti-correlated mass
(supported on pairs (x, y) where v ⊤ Ψ(x) and v ⊤ Ψ(y) take opposite signs) become
feasible and stall
RR
the LP. At any such non-product dual Π, the empirical Gram matrix GΠ :=
Ψ(x)Ψ(y)⊤ dΠ(x, y)
exhibits a strictly negative eigenvalue λmin (GΠ ) < 0. Extracting a corresponding eigenvector v adds
the valid rank-1 cut
ZZ
2
(v ⊤ Ψ(x))(v ⊤ Ψ(y)) d(µ ⊗ µ) = E[v ⊤ Ψ(X)] ≥ 0,
[0,1]2

cutting off Π. Iterating this spectral separation alongside semi-infinite violation cuts drives the
certified bound smoothly from 0.4658 down to 227/500 = 0.4540.
8


Figure 2: (a) Exact-Q certified pre-margins LB − UB (translucent bars) and guaranteed net
contradiction margins LB − UB − vH > 2 × 10−4 (solid bars, reflecting the adaptive quadtree
stopping buffer; true continuum slacks are 10×–100× larger, see Table 2) across all 12 contiguous
rational slices partitioning θ ∈ [0, 1] at α = 227/500 = 0.4540. (b) Optimal dyadic hat weight profiles
w0 (t) ≥ 0 in representative overflow regimes.

5

Exact-Q Continuum Certification and Three-Layer Verification

The floating-point cutting-plane solver (scripts/generate certificates.py) is treated strictly as
an untrusted oracle: it exports 12 compact rational certificates (coefficients rounded to denominator
105 , PSD vectors to denominator 104 ) in certificates/erdos791 certs.json. The proof of
Theorem 1.1 relies solely on the independent three-layer verification stack documented below.

5.1

Layer 1: Zero-Float AST-Audited Exact-Q Continuum Verifier

The standalone script scripts/verify zero float.py verifies all 12 slices from first principles using
exclusively Python arbitrary-precision integers and fractions.Fraction. At startup, it parses its
own AST and enforces zero floating-point literals, zero ast.Div (/), zero ast.Pow (**), and zero
imports of math, numpy, scipy, or mpmath, and asserts all nonnegativity constraints ρk ≥ 0, σr ≥ 0,
wj ≥ 0 on every parsed certificate. Its soundness invariants are:
1. Scaled-integer directed-rounding interval arithmetic (S = 1012 , internal P = 1024 ):
Every real value is enclosed in [a/S, b/S] (a, b ∈ Z) via exact integer floor/ceil divisions and
exact Newton integer square roots (r2 ≤ n < (r + 1)2 ). Transcendentals are certified at internal
precision P = 1024 with explicit alternating-series remainder bounds added before rounding
outward to S:
 π via Machin’s formula π = 16 arctan(1/5) − 4 arctan(1/239) (44 and 20 alternating terms
plus next positive term), certifying 3141592653589/1012 < π < 3141592653590/1012 ;
 cos(x) via exact 2π-reduction onto [−π, π], even parity cos(−a) = cos(a) onto [0, π],
and reflection cos(π − a) = − cos(a) onto [0, 2] (where the margin above π/2 absorbs
tiny π-interval endpoints),
by 2M = 28 nonzero alternating even terms (14
P followed
k r 2k /(2k)!, terminating on an odd negative term) plus
sign-alternating pairs, 27
(−1)
k=0
the explicit outward-rounded positive remainder bound ⌈P · r56 /56!⌉ = 1 ULP at scale
P = 1024 (since r56 /56! < 10−57 ≪ P −1 ), with sin(θ) = cos(θ − π/2) and exact criticalpoint checks on non-trivial intervals;
 e−x (xP≥ 0) via exact dyadic halving r = x/2k ∈ [0, 1], then 2M = 24 alternating
j j
terms 23
j=0 (−1) r /j! (terminating on an odd negative term) plus the explicit positive

9


Figure 3: (a) Certified 2D dual slack target(x, y) + vH − H(x, y) ≥ 0 across [0, 1]2 for Slice S05
(θ ∈ [0.4, 0.5]), showing exact nonnegativity on both sides of x + y = 1. (b) Two-domain Minkowski
hull Z(π/2, [0.4, 0.5]) in the z = µ̂(u)2 = a + ib plane together with the convex upper parabola
4M 2 a + b2 = 4M 4 and linear tangent SOS lower certificate 4M 2 a + 2b0 b = 4M 4 + b20 .
remainder bound ⌈r24 /24!⌉P ≤ ⌈P/24!⌉ = 2 ULPs at P = 1024 , followed by k interval
squarings.
2. Exact closed-form integrals for Rlb (τ )R and Ddiag : For any ramp knot τ = k/16, let
√
√
τ
F1/2 := max(0, 1 − ε1,hi ). When τ ≤ 1/2, 0 Flb (x) dx = 23 c τ 3/2 . When τ > 1/2, because
√
F (x) ≥ cx and F (x) ≥ F1/2 both hold everywhere on [1/2, τ ], choosing any deterministic
2 /c)) gives the unconditionally sound
rational split point bcut ∈ [1/2, τ ] (picked near min(τ, F1/2
closed-form lower bound
τ Rlb (τ ) ≥

2√
2√
3/2 
c (1/2)3/2 + F1/2 (bcut − 1/2) +
c τ 3/2 − bcut ,
3
3

evaluated strictly in directed-rounding interval arithmetic. Similarly, the Lebesgue integral
in (13) is evaluated via the exact closed form




Z 1
−s
X
X
a
1
−
e
sin
u
1
−
cos
u
2
.
+
δu
+ ζu
c
Ddiag (t) dt = c  S +
ηs
3
s
u
u
0
s∈{1,2,4,8}

u∈U

3. Exact Fourier hull and guarded parabola-tangent pinning: For each u ∈ U, Lemma 3.1
is executed with nseg ∈ {96, 128} arc segments (enclosing every irrational arc endpoint and
tangent intersection in an exact scale-S interval box before evaluating directional maxima
and rounding each hk upward) and Ndir = 120 exact integer directions via half-plane-tracked
Sutherland–Hodgman clipping (keeping every vertex a fresh 2 × 2 Cramer solution; an empty
clipped polygon would immediately certify infeasibility). Crucially, Lemma 3.2(3) lower pinning
is invoked strictly for the 4 frequencies u ∈ {π/4, π/2, 3π/4, π} (u ≤ π, where sin(ux) ≥ 0
guarantees S ≥ 0) when L2 > 0; for all 8 frequencies u > π (or whenever L2 = 0), the verifier
uses only
√ the unconditional modulus box [−U, U ] × [−U, U ] with the scale-S outward ceiling
U := ⌈ U2 ⌉S (see Table 3 in Appendix A).
4. Exact 1D and branchwise 2D second-order Taylor continuum certification: For
Ddiag (t) on [0, 1] and [1, 2], adaptive bisection with exact 2nd-order Taylor remainders certifies
D0,min and D1,min . On [0, 1]2 , by symmetry H(x, y) = H(y, x) we cover {0 ≤ x ≤ y ≤ 1} by
a finite quadtree of dyadic leaf squares B = [x0 , x0 + h] × [y0 , y0 + h] with h = 2−d ≤ 1/16
10


(d ≥ 4) and x0 = ih, y0 = jh (i, j ∈ Z≥0 ). Each square B is split along its anti-diagonal
x + y = x0 + y0 + h into closed lower and upper right triangles T− and T+ . By induction on
d ≥ 4, 2d−4 is an integer so x ∈ [ih, (i + 1)h] and y ∈ [jh, (j + 1)h] never contain any ramp
knot k/16 in their interiors; likewise, on any triangle T ∈ {T− , T+ }, the sum s = x + y ranges
over [slo , shi ] of width h (either [(i + j)h, (i + j + 1)h] for T− or [(i + j + 1)h, (i + j + 2)h] for
T+ ), which is always contained in a unique knot interval [r/16, (r + 1)/16] and never straddles
x + y = 1 in its interior.
We define the smooth affine target branch targetT on each closed triangle T ∈ {T− , T+ }
covering all four positions relative to x + y = 1:
 if shi ≤ 1 (covering T− whenever x0 + y0 + h ≤ 1 and T+ whenever x0 + y0 + 2h ≤ 1),
targetT (x, y) is the affine restriction of cin − w0 (x + y) to the unique knot interval
[r/16, (r + 1)/16] ⊇ [slo , shi ], which equals target(x, y) everywhere on closed T (including
any boundary points on x + y = 1);
 if slo ≥ 1 (covering T+ whenever x0 + y0 + h ≥ 1 and T− whenever x0 + y0 ≥ 1),
targetT (x, y) := cin + dco constantly on closed T , matching target(x, y) everywhere on
T \ {x + y = 1} and extending continuously to any boundary point of T on x + y = 1.

Each branch GT := H − targetT is therefore individually C ∞ on closed T . Globally across
the union of all leaf triangles covering {0 ≤ x ≤ y ≤ 1}: every point with x + y < 1 lies in
a leaf triangle with shi ≤ 1; every point with x + y > 1 lies in a leaf triangle with slo ≥ 1;
and every boundary point (x, y) on x + y = 1 (0 ≤ x ≤ 1/2, y = 1 − x) is a limit point of
{x + y < 1} ∩ {0 ≤ x ≤ y ≤ 1} and thus lies in at least one closed leaf triangle T with shi ≤ 1
(either on the hypotenuse of a T− with x0 + y0 + h = 1 or at the top-right vertex of a T+
with x0 + y0 + 2h = 1), where targetT (x, y) = cin − w0 (1) = target(x, y). Hence certifying
maxT GT ≤ vH across all leaf triangles T proves H(x, y) ≤ target(x, y) + vH pointwise on all
of [0, 1]2 . Expanding each smooth branch GT (T ∈ {T− , T+ }) separately around the shared
hypotenuse midpoint m = (x0 + h/2, y0 + h/2) ∈ T− ∩ T+ using its own one-sided value GT (m)
and gradient ∇GT (m) (with |∆x|, |∆y| ≤ h/2 and ∇2 targetT ≡ 0) gives

max GT (x, y) ≤ max GT (m) + ∇GT (m) · (v − m)
(x,y)∈T

v∈Vert(T )


h2 
max(0, Hxx (B)) + 2 |Hxy |(B) + max(0, Hyy (B)) ,
8
P
⊤
19×19 (after
where HPSD is evaluated via its exact rational Gram matrix M = R
r=1 σr vr vr ∈ Q
asserting every σr ≥ 0), preserving exact cross-term cancellations inside interval arithmetic.
+

Early-stopping quadtree buffer vs. true continuum slack. To avoid unnecessary subdivision
far from feasibility boundaries, the verifier halts subdividing any square B as soon as its certified
upper bound drops below (LB − UB) − 2 × 10−4 . Thus the column “Cert. vH ” in Table 2 is an
early-stopped certified upper bound on max[0,1]2 (H − target), whereas the empirical fine-grid peak
(also reported in Table 2) lies 2.5×–136× below LB − UB (giving empirical gaps (LB − UB) − Peak
from +0.00428 on S12 up to +0.13935 on S02). Every single slice attains a strictly positive exact-Q
net contradiction margin LB − UB − vH > 2 × 10−4 > 0, completing the proof of Theorem 1.1.

5.2

Layer 2: Constructive Lean 4.36.0 Formalization (Init-Only)

To eliminate logical bugs in the algebraic, moment, sum-of-squares, pinning, and duality core, we
formalized 44 constructive theorems in lean/Erdos791Duality.lean and audited every theorem
in lean/AuditAxioms.lean under Lean 4.36.0 with -DwarningAsError=true and zero external
dependencies (Init-only, no Mathlib). Formalized results include:
 Exact unreduced rational arithmetic (RatQ) with transitive equality/order and square/product
nonnegativity;

11


Table 2: Complete exact-Q continuum certification ledger across all 12 contiguous rational slices
partitioning θ ∈ [0, 1] at α = 227/500 = 0.4540 (c = 227/250, ε = 23/250, scale S = 1012 , certificate
SHA-256 6ed33704ebb69139...). Displayed 6-decimal entries truncate exact scaled integers (val S
// 10^6, which can differ by 10−6 across columns while exact integers satisfy pre margin S vH hi S = net margin S > 0). “Peak” reports the empirical fine-grid max(H − target); “Cert. vH ”
is the early-stopped exact-Q upper bound halting below (LB − UB) − 2 × 10−4 .
Slice

[θlo , θhi ]

LB − UB

Peak

Cert. vH

Net (> 0)

2D sq.

1D cells

PSD

S01
S02
S03
S04
S05
S06
S07
S08
S09
S10
S11
S12

[0/10, 1/10]
[1/10, 2/10]
[2/10, 3/10]
[3/10, 4/10]
[4/10, 5/10]
[5/10, 6/10]
[6/10, 7/10]
[7/10, 8/10]
[16/20, 17/20]
[17/20, 18/20]
[18/20, 19/20]
[19/20, 20/20]

+0.042569
+0.140383
+0.096568
+0.049827
+0.058631
+0.024455
+0.049719
+0.017373
+0.008411
+0.016875
+0.019097
+0.006755

0.00056
0.00103
0.00396
0.00068
0.00231
0.00156
0.00306
0.00199
0.00330
0.00104
0.00348
0.00248

+0.042347
+0.140128
+0.096333
+0.049591
+0.058216
+0.024243
+0.049514
+0.017173
+0.008211
+0.016665
+0.018896
+0.006554

+0.000222
+0.000255
+0.000234
+0.000236
+0.000415
+0.000211
+0.000205
+0.000200
+0.000200
+0.000209
+0.000200
+0.000200

8,408
5,449
7,600
10,435
16,458
24,922
16,299
29,995
78,380
44,201
54,130
67,747

138 + 116
100 + 96
108 + 108
108 + 150
124 + 180
86 + 106
126 + 110
124 + 108
120 + 122
120 + 126
120 + 106
126 + 116

14
13
17
20
28
23
27
30
33
34
33
36

Total

[0, 1]

364,024

2,844

308

All 12/12 slices PASS (> 2 × 10−4 )

 All four parabola-tangent SOS identities and all five pinning theorems of Lemma 3.2, plus
Lagrange’s 2D identity and modulus projection lower bound;
 Finite-support product expectation monotonicity, linearity, rank-1 factorization, PSD sumof-squares nonnegativity (psd sos sum nonneg), the quadratic moment identity (quad moment
identity), the CDF square bound (cdf sq ge conv lower), and the tail overflow bound (tail
sq le overflow);
 Discrete Rohrbach diagonal-representation accounting, Master Duality Contradiction (master
duality contradiction), constructive completeness of the 12-slice partition of [0, 1] (slice
partition covers unit interval), and the 89-year record chain (historical record chain,
reciprocal record beats all).

Running AuditAxioms.lean confirms that all 44/44 theorems depend only on {propext, Quot.sound}
(or no axioms), with zero sorryAx, zero Classical.choice, and zero Lean.ofReduceBool.

5.3

Layer 3: Adversarial Cross-Validation and Tampering Suite

The independent test suite tests/test adversarial.py (8/8 tests passing under pytest) crossvalidates Layer 1 against an independent floating-point evaluator and adversarial stress tests:
(1) AST zero-float purity check; (2) exact parameter consistency and record dominance; (3) unitinterval partition completeness; (4) soundness of all Machin π, cos / sin, and exp enclosures against
IEEE-754 references; (5) 2,000 randomized adversarial tests of the parabola-tangent SOS pinning
theorems; (6) evaluation of all 12 slices on 4,000 random points, corners, and x + y = 1 ± 10−9
boundaries confirming max(H − target) ≤ vH , plus verification of moment/CDF/tail identities
on real finite additive 2-bases; (7) certificate tampering detection confirming that perturbing cin
causes Layer 1 to reject; and (8) SHA-256 checksum matching between erdos791 certs.json and
verified manifest.json.
Remark 5.1 (Explicit Verification Boundary). The Lean 4 kernel (Layer 2) formally certifies
the finite-support algebraic, sum-of-squares, parabola-tangent pinning, master duality, partitioncompleteness, and rational record-dominance core. The analytic weak-∗ limit (Theorem 2.1) and
Borel-measure duality (Theorem 4.1) are proved in full in Sections 2–4, and the numerical continuum
12


certification of all 12 rational certificates across [0, 1]2 is performed by the AST-audited exact-Q
verifier (Layer 1) and cross-checked by the adversarial test suite (Layer 3).

6

The Continuous Abel Benchmark (π/8) and Open Problems

Theorem 1.1 proves a stronger statement than the discrete bound on Erdős Problem #791: it rules
out any Borel probability measure µ ∈ P([0, 1]) satisfying (µ ∗ µ)(E) ≥ 227
250 Leb(E) on [0, 1]. How
far can continuous measure relaxations alone push α?
R1
Consider the explicit Abel density f∗ (x) := 2√1 x on (0, 1], which satisfies 0 f∗ (x) dx = 1. For
every t ∈ (0, 1], the Beta integral gives the exact flat autoconvolution
Z
dx
1 t
π
p
(f∗ ∗ f∗ )(t) =
≈ 0.785398,
=
4 0
4
x(t − x)
corresponding to αAbel = π8 ≈ 0.392699 (and g(n)2 /n ≈ 8/π ≈ 2.546479). Moreover, for any signed
R1
perturbation ν on [0, 1] with ν([0, 1]) = 0, the Abel-inversion identity 0 (1 − t)−1/2 (f∗ ∗ ν)(t) dt =
π
of the continuous autoconvolution
2 ν([0, 1]) = 0 shows that f∗ is a first-order stationary point R
2
−1
problem. Note that µ∗ has overflow fraction θ∗ = (1 − π/4)
1 (f∗ ∗ f∗ )(t) dt = 1 (since r0 ≡ 0),
directly explaining why our tightest slices occur in S09–S12 (θ ∈ [0.80, 1.00]). Numerical multi-start
optimization over discretized densities on [0, 1] consistently converges to c ≈ π/4, motivating three
sharp open problems:
Open Problem 6.1 (Pushing Spectral PSD Certificates Toward 0.450 and π/8). Enlarging the
smooth PSD basis Ψ(x) beyond Ktrig = 8 (e.g. Ktrig = 12–16) and refining θ-slices near [0.80, 1.00]
should push the certified upper bound below 0.450. What is the practical limit of two-domain
pinned-phase SDP duality?
Open Problem 6.2 (Exact Continuous Extremum). Does the Abel density f∗ (x) = 2√1 x attain the
exact continuous supremum

π
sup sup c ≥ 0 : (µ ∗ µ)(E) ≥ c Leb(E) for all Borel E ⊆ [0, 1] = ?
4
µ∈P([0,1])
If so, αAbel = π/8 ≈ 0.3927 is an insurmountable barrier for any proof passing solely through the
continuous autoconvolution relaxation (1).
Open Problem 6.3 (Bridging the Discrete–Continuous Gap). Between Kohonen’s discrete lower
bound 85/294 ≈ 0.2891 and the continuous barrier π/8 ≈ 0.3927 lies a gap of > 0.103. Incorporating
genuinely discrete arithmetic constraints (such as modular residue-class distributions or boundedenergy sumset restrictions) into our dual framework remains an exciting challenge.
Reproducibility. All source code, exact rational certificates (certificates/erdos791 certs.json),
the SHA-256 verification manifest, Lean 4.36.0 files, adversarial tests, and figure scripts are released
under the MIT license at https://github.com/lluiseriksson/erdos-791-additive-2-bases.

A

Worked Certificate Data for Slice S02 (θ ∈ [1/10, 2/10])

To make the numerical certificate structure directly auditable inside the manuscript, Tables 3
and 4 display the complete certified per-frequency Fourier boxes (from Lemmas 3.1–3.2) and every
nonzero linear/diagonal/hat coefficient for representative Slice S02 (θ ∈ [1/10, 2/10], ε0,lo = 184/2500,
ε0,hi = 207/2500, ε1,lo = 23/2500, ε1,hi = 46/2500). On Slice S02, the 1D verifier certifies D0,min =
3.112072212725 on [0, 1] (100 cells) and D1,min = −5.601339251807 on [1, 2] (96 cells), paired with
13 rank-1 PSD terms with nonnegative weights σr ≥ 0 and vectors vr ∈ 10−4 Z19 (archived verbatim
in erdos791 certs.json), yielding LB(H) − UB(H) = +0.140383269300 against an empirical peak
violation of 0.00103 and an early-stopped certified bound vH = +0.140128030883 (5,449 squares, net
margin +0.000255238417 > 0).
13


Table 3: Exact certified Fourier box enclosures for Slice S02 (θ ∈ [1/10, 2/10]) computed by
certify fourier box (displayed to 6 decimals). Notice that Lemma 3.2(3) lower pinning is applied
strictly for u ≤ π (m ∈ {1, 2, 3, 4}); for all u > π (m ≥ 6), only the symmetric modulus box [−U, U ]2
is used.
m

u = mπ/4

Cmin (u)

Cmax (u)

Smin (u)

Smax (u)

L2 (u)

U2 (u)

1
2
3
4

π/4
π/2
3π/4
π

+0.956679
+0.842210
+0.683462
+0.492417

+0.969508
+0.881886
+0.748415
+0.595043

+0.178122
+0.331236
+0.436473
+0.492417

+0.213790
+0.392615
+0.522341
+0.595043

+0.959259
+0.856520
+0.719795
+0.559629

+0.976177
+0.906834
+0.798462
+0.660954

6
8
10
12
16
20
24
32

3π/2
2π
5π/2
3π
4π
5π
6π
8π

−0.603745
−0.303412
−0.505506
−0.533593
−0.303412
−0.455688
−0.303412
−0.303412

+0.603745
+0.303412
+0.505506
+0.533593
+0.303412
+0.455688
+0.303412
+0.303412

−0.603745
−0.303412
−0.505506
−0.533593
−0.303412
−0.455688
−0.303412
−0.303412

+0.603745
+0.303412
+0.505506
+0.533593
+0.303412
+0.455688
+0.303412
+0.303412

+0.202039
+0.000000
+0.071470
+0.100655
+0.000000
+0.023582
+0.000000
+0.000000

+0.364508
+0.092059
+0.255536
+0.284722
+0.092059
+0.207652
+0.092059
+0.092059

References
[1] H. Rohrbach, Ein Beitrag zur additiven Zahlentheorie, Math. Z. 42 (1937), 1–30.
[2] L. Moser, On the representation of 1, 2, . . . , n by sums, Acta Arith. 6 (1960), 11–13.
[3] J. Riddell, On bases for sets of integers, Master’s thesis, University of Alberta, 1960.
[4] L. Moser, J. R. Pounder, and J. Riddell, On the cardinality of h-bases for n, J. London Math.
Soc. 44 (1969), 397–407.
[5] W. Klotz, Extremalbasen mit fester Elementeanzahl, J. Reine Angew. Math. 237 (1969), 194–220.
[6] A. Mrose, Untere Schranken für die Reichweiten von Extremalbasen fester Ordnung, Abh. Math.
Sem. Univ. Hamburg 48 (1979), 118–124.
[7] C. S. Güntürk and M. B. Nathanson, A new upper bound for finite additive bases, Acta Arith.
124 (2006), 235–255.
[8] G. Yu, Upper bounds for finite additive 2-bases, Proc. Amer. Math. Soc. 137 (2009), no. 1,
11–18.
[9] G. Yu, A new upper bound for finite additive h-bases, J. Number Theory 156 (2015), 95–104.
[10] S. M. Alzahrani, The Upper Bound of Finite Additive 2-Bases, Master’s thesis, Kent State
University, 2016 (advisor: G. Yu).
[11] J. Kohonen, An improved lower bound for finite additive 2-bases, J. Number Theory 174 (2017),
518–524.
[12] T. F. Bloom, Erdős Problem #791, https://www.erdosproblems.com/791 (accessed December
2026).

14


Table 4: Complete exact rational scalar, Laplace, Fourier, and dyadic hat coefficients for Slice S02
(all entries in 10−5 Z; omitted terms are identically 0). Fourier coefficients (βm , γm , δm , ζm ) are
subscripted by the integer index m corresponding to frequency u = mπ/4 in (8)–(9). Combined
with 13 nonnegative-weight rank-1 PSD terms in erdos791 certs.json, this certifies infeasibility
on θ ∈ [1/10, 2/10].
Parameter
c0
cin
dco
η2
η4
η8
ζ3
γ4
ζ4
δ12
ζ12
δ20
ζ20

105 × val
−4,000,000
−3,343,912
+224,628
+78,325
+800,000
+800,000
−38,749
+509,439
−11,178
+388,078
+800,000
+133,369
+207,553

Parameter

105 × val

Parameter

δ6
ζ6
β8
γ8
δ8
ζ8
δ10
ζ10
γ12
γ16
δ16
ζ16

−800,000
−508,364
−94,574
−800,000
−698,201
+1,981
−625,103
+800,000
+160,328
−381,008
+193,781
+198,904

γ24
δ24
ζ24
γ32
δ32
ζ32
w0 , w1
w2 , w3
w7 , w8
w11 , w12
w13 , w14
w15

15

105 × val
−242,071
+23,268
+70,175
−76,949
+17,863
+20,514
127,259; 116,646
112,075; 42,907
10,569; 3,989
15,779; 29,052
43,470; 72,672
79,779
