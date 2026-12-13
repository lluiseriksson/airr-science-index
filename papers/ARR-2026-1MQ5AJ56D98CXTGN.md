# Exact Inexact-Gradient Polyak--Łojasiewicz Noise Floors, Accelerated Nesterov Lyapunov Stability, Ball-Completion Reflected Resolvent Contraction, and Weighted Frank--Wolfe Duality Certificates

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1MQ5AJ56D98CXTGN/](https://airr.science/papers/ARR-2026-1MQ5AJ56D98CXTGN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1MQ5AJ56D98CXTGN/ARR-2026-1MQ5AJ56D98CXTGN-v1.pdf](https://airr.science/papers/ARR-2026-1MQ5AJ56D98CXTGN/ARR-2026-1MQ5AJ56D98CXTGN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1MQ5AJ56D98CXTGN` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Applied mathematics, Numerical analysis
- **Keywords:** convex optimization, Polyak-Łojasiewicz inequality, Nesterov accelerated gradient, Douglas-Rachford splitting, mirror descent, Frank-Wolfe algorithm
- **AIRR-RATING-1.4 Screening:** 3.18/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24660041](https://doi.org/10.5281/zenodo.24660041) · **ARK:** [ark:/77985/a1arr20261mq5aj56d98cxtgn.v1](https://n2t.net/ark:/77985/a1arr20261mq5aj56d98cxtgn.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Inexact-Gradient Polyak--Łojasiewicz Noise Floors, Accelerated Nesterov Lyapunov Stability, Ball-Completion Reflected Resolvent Contraction, and Weighted Frank--Wolfe Duality Certificates. AIRR.SCIENCE, ARR-2026-1MQ5AJ56D98CXTGN (v1). https://airr.science/papers/ARR-2026-1MQ5AJ56D98CXTGN/ https://doi.org/10.5281/zenodo.24660041

```bibtex
@article{arr_2026_1mq5aj56d98cxtgn,
  author  = {Lluis Eriksson},
  title   = {{Exact Inexact-Gradient Polyak--Łojasiewicz Noise Floors, Accelerated Nesterov Lyapunov Stability, Ball-Completion Reflected Resolvent Contraction, and Weighted Frank--Wolfe Duality Certificates}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1MQ5AJ56D98CXTGN (v1)},
  url     = {https://airr.science/papers/ARR-2026-1MQ5AJ56D98CXTGN/},
  doi     = {10.5281/zenodo.24660041},
}
```

## Abstract

We establish four self-contained, non-asymptotic quantitative theorems in first-order optimization and monotone operator splitting with explicit, exception-free constants. First, after giving a five-line derivation of Baillon-Haddad co-coercivity, we analyze perturbed gradient descent x_{k+1} = x_k - eta(grad f(x_k) + e_k) on L-smooth (not necessarily convex) mu-Polyak-Łojasiewicz functions, proving a step-size-independent steady-state noise floor eps^2/(2 mu) for every eta in (0, 1/L] (attained with exact equality on isotropic quadratics under constant adversarial error) together with an explicit inexact contraction envelope across the entire stability range eta in (0, 2/L). Second, for L-smooth mu-strongly convex objectives under adversarial gradient errors ||e_k||_2 <= eps, we establish an eight-line Lyapunov stability proof for Nesterov's accelerated gradient method yielding Phi_K <= (1 - (1/2) sqrt(mu/L))^K Phi_0 + (2/mu) eps^2, retaining accelerated sqrt(L/mu) decay at only four times the unaccelerated noise floor while recovering exact (1 - sqrt(mu/L))^K Phi_0 convergence when eps = 0. Third, via an exact ball-completion identity ||(R_{gamma grad g} x - R_{gamma grad g} y) - c(gamma)(x - y)||_2 <= rad(gamma)||x - y||_2 for the reflected resolvent, we prove sharp non-asymptotic linear contraction factors rho_DR(gamma) for Peaceman-Rachford and (1 + rho_DR(gamma))/2 for Douglas-Rachford splitting on composite g + h with arbitrary nonsmooth closed convex h. Fourth, pairing Bregman mirror descent fixed-horizon and anytime rates with a three-line (k + 2)-weighted telescoping proof for open-loop Frank-Wolfe, we prove an initialization-free primal-dual gap certificate min_{floor(K/2) <= k < K} g_FW(x_k) <= 2(1 + ln 2) C_f / ceil(K/2) for every K >= 2, verified across 538 checks.

## Full Text

Exact Inexact-Gradient Polyak–Łojasiewicz Noise
Floors, Accelerated Nesterov Lyapunov Stability,
Ball-Completion Reflected Resolvent Contraction,
and Weighted Frank–Wolfe Duality Certificates
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
November 29, 2026
Abstract
We establish four self-contained, non-asymptotic quantitative theorems in first-order
optimization and monotone operator splitting with explicit, exception-free constants. First,
after giving a five-line derivation of Baillon–Haddad co-coercivity, we analyze perturbed
gradient descent xk+1 = xk −η(∇f(xk)+ek) on L-smooth (not necessarily convex) µ-Polyak–
Łojasiewicz functions, proving a step-size-independent steady-state noise floor ε2/(2µ) for
every η ∈(0, 1/L] (attained with exact equality on isotropic quadratics under constant
adversarial error) together with an explicit inexact contraction envelope across the entire
stability range η ∈(0, 2/L).
Second, for L-smooth µ-strongly convex objectives under
adversarial gradient errors ∥ek∥2 ≤ε, we establish an eight-line Lyapunov stability proof for
Nesterov’s accelerated gradient method yielding ΦK ≤(1 −1
2
p
µ/L)KΦ0 + 2
µε2—retaining
accelerated
p
L/µ decay at only four times the unaccelerated noise floor while recovering
exact (1 −
p
µ/L)KΦ0 convergence when ε = 0.
Third, via an exact ball-completion
identity ∥(Rγ∇gx −Rγ∇gy) −c(γ)(x −y)∥2 ≤rad(γ)∥x −y∥2 for the reflected resolvent
Rγ∇g = 2(I +γ∇g)−1−I, we prove sharp non-asymptotic linear contraction factors ρDR(γ) =
max(|1 −γµ|/(1 + γµ), |1 −γL|/(1 + γL)) for Peaceman–Rachford and (1 + ρDR(γ))/2 for
Douglas–Rachford splitting on composite objectives g + h with arbitrary proper nonsmooth
closed convex h. Fourth, pairing Bregman mirror descent’s fixed-horizon and explicit anytime
rates with a three-line (k + 2)-weighted telescoping proof for open-loop Frank–Wolfe (γk =
2/(k+2)), we prove an initialization-free primal–dual gap certificate min⌊K/2⌋≤k<K gFW(xk) ≤
2(1+ln 2) Cf
⌈K/2⌉
for every K ≥2. All four theorems are verified across 538 deterministic numerical
checks.
1
Introduction and Relation to Prior Work
Quantitative first-order optimization and operator-splitting algorithms rely on explicit non-
asymptotic contraction factors, noise-stability ceilings, and computable duality-gap certificates [8,
2]. Four key themes dominate modern analysis: (i) non-convex linear convergence under the
Polyak–Łojasiewicz (PL) inequality [7] and sensitivity to inexact gradients; (ii) Lyapunov
potential proofs of Nesterov acceleration [8, 1] and its quantitative error accumulation under
inexact oracles [4]; (iii) sharp contraction rates of reflected resolvents in Peaceman–Rachford and
Douglas–Rachford splitting [5]; and (iv) Bregman mirror descent [3] alongside affine-invariant
primal–dual gap certificates for Frank–Wolfe conditional gradient methods [6].
Here we unify all four pillars through elementary, completely self-contained, finite-horizon
proofs valid without asymptotic O(·) constants: exact Baillon–Haddad co-coercivity and sharp
1


inexact-gradient µ-PL noise floors across (0, 2/L) (Theorem 2.1); an explicit Lyapunov bound
for inexact strongly convex Nesterov acceleration (Theorem 3.1); a four-line ball-completion
derivation of sharp Peaceman–Rachford and Douglas–Rachford contraction factors (Theorem 4.1);
and fixed-horizon/anytime mirror descent paired with an initialization-free (k + 2)-weighted
Frank–Wolfe duality gap bound (Theorem 5.1).
2
Baillon–Haddad Co-Coercivity and Inexact Polyak–Łojasiewicz
Envelopes
A differentiable function f : Rd →R is L-smooth (L > 0) if ∥∇f(x)−∇f(y)∥2 ≤L∥x−y∥2 for all
x, y ∈Rd, which implies the quadratic descent upper bound f(y) ≤f(x)+⟨∇f(x), y−x⟩+ L
2 ∥y−
x∥2
2. It satisfies the µ-Polyak–Łojasiewicz (µ-PL) condition (µ > 0) if f∗:= infx∈Rd f(x) > −∞
and 1
2∥∇f(x)∥2
2 ≥µ(f(x) −f∗) for all x ∈Rd. Note that for any nonconstant L-smooth µ-PL
function, µ ≤L holds automatically (picking x with f(x) > f∗and testing y = x−1
L∇f(x) gives
f(x) −f∗≥
1
2L∥∇f(x)∥2
2 ≥µ
L(f(x) −f∗)); in Theorem 2.1(b) we assume 0 < µ ≤L explicitly
so that constant functions are covered without exception.
Theorem 2.1 (Baillon–Haddad Co-Coercivity and Sharp Inexact-Gradient µ-PL Envelopes). (a)
(Baillon–Haddad Co-Coercivity.) If f : Rd →R is convex and L-smooth (L > 0), then for
all x, y ∈Rd,
f(y)−f(x)−⟨∇f(x), y−x⟩≥1
2L∥∇f(y)−∇f(x)∥2
2,
⟨∇f(x)−∇f(y), x−y⟩≥1
L∥∇f(x)−∇f(y)∥2
2.
(1)
(b) (Sharp Step-Independent Inexact µ-PL Noise Floor and Full (0, 2/L) Stability Envelope.)
Suppose f : Rd →R is L-smooth and µ-PL with 0 < µ ≤L (not necessarily convex), and
consider perturbed gradient descent xk+1 = xk −η(∇f(xk) + ek) with arbitrary gradient
errors ek ∈Rd.
(i) For every step size η ∈(0, 1/L] and every K ≥0,
f(xK) −f∗≤(1 −µη)Kf(x0) −f∗ + η
2
K−1
X
k=0
(1 −µη)K−1−k∥ek∥2
2.
(2)
In particular, whenever ∥ek∥2 ≤ε for all k < K, f(xK)−f∗≤(1−µη)K(f(x0)−f∗)+ ε2
2µ,
and the steady-state noise floor ε2
2µ is sharp (attained on f(x) = µ
2∥x∥2
2 under constant
adversarial error ek ≡−εu, ∥u∥2 = 1).
(ii) Across the full stability range η ∈(0, 2/L) and for any parameter θ ∈(0, 1), setting
ρη,θ := 1 −µη(2 −Lη)(1 −θ) ∈(0, 1),
f(xk+1) −f∗≤ρη,θ
f(xk) −f∗ + η
2
 
Lη + (1 −Lη)2
θ(2 −Lη)
!
∥ek∥2
2.
(3)
Proof. Part (a). Fix x ∈Rd and define ϕx(z) := f(z) −⟨∇f(x), z⟩. Then ϕx is convex, L-
smooth, and satisfies ∇ϕx(x) = 0, so x minimizes ϕx globally. Evaluating L-smoothness of ϕx at
z = y −1
L∇ϕx(y) yields ϕx(x) ≤ϕx(y −1
L∇ϕx(y)) ≤ϕx(y) −1
2L∥∇ϕx(y)∥2
2, which rearranges to
the first inequality in (1). Adding the symmetric inequality with x and y swapped yields the
second.
Part (b). Let gk := ∇f(xk). By L-smoothness along xk+1 −xk = −η(gk + ek),
f(xk+1) −f(xk) ≤−η

1 −Lη
2

∥gk∥2
2 −η(1 −Lη)⟨gk, ek⟩+ Lη2
2 ∥ek∥2
2.
(4)
2


For (i), when η ∈(0, 1/L] we have 1 −Lη ≥0, so −η(1 −Lη)⟨gk, ek⟩≤
η(1−Lη)
2
(∥gk∥2
2 +
∥ek∥2
2).
Substituting into (4) simplifies both coefficients identically to f(xk+1) −f(xk) ≤
−η
2∥gk∥2
2 + η
2∥ek∥2
2.
Applying µ-PL (1
2∥gk∥2
2 ≥µ(f(xk) −f∗)) yields f(xk+1) −f∗≤(1 −
µη)(f(xk) −f∗) + η
2∥ek∥2
2, and unrolling from k = 0 to K −1 proves (2) [7]. When ∥ek∥2 ≤ε,
η
2
PK−1
j=0 (1 −µη)jε2 ≤η
2 · ε2
µη = ε2
2µ (with 00 := 1 when µ = L and η = 1/L). For sharpness, on
f(x) = µ
2∥x∥2
2 with ek ≡−εu (∥u∥2 = 1), xk+1 = (1 −µη)xk + ηεu →ε
µu as k →∞, where
f(x∞)−f∗= ε2
2µ. For (ii), when η ∈(0, 2/L) and θ ∈(0, 1), apply Young’s inequality |⟨gk, ek⟩| ≤
τ
2∥gk∥2
2 +
1
2τ ∥ek∥2
2 with τ := θ(2−Lη)
|1−Lη|
(or drop the cross term directly when Lη = 1) in (4),
obtaining f(xk+1) −f(xk) ≤−η(2−Lη)(1−θ)
2
∥gk∥2
2 + η
2
Lη + (1−Lη)2
θ(2−Lη)
∥ek∥2
2; since η(2 −Lη) ≤1/L
and µ ≤L, µη(2 −Lη)(1 −θ) ∈(0, 1), and applying µ-PL proves (3).
3
Inexact Strongly Convex Nesterov Acceleration via Lyapunov
Potential
Let f : Rd →R be L-smooth and µ-strongly convex (0 < µ ≤L) with unique minimizer x∗
and f∗:= f(x∗). Set α :=
p
µ/L ∈(0, 1], initialize z0 := x0 ∈Rd, and consider Nesterov’s
constant-momentum scheme [8] driven by adversarial inexact gradients gk + ek (gk := ∇f(yk)):
yk := xk + αzk
1 + α
,
xk+1 := yk −1
L(gk + ek),
zk+1 := (1 −α)zk + αyk −α
µ(gk + ek). (5)
Define the Lyapunov potential Φk := f(xk) −f∗+ µ
2∥zk −x∗∥2
2.
Theorem 3.1 (Exact and Adversarial Inexact Strongly Convex Nesterov Stability). For every L-
smooth, µ-strongly convex f : Rd →R (0 < µ ≤L) and arbitrary gradient errors {ek}k≥0 ⊂Rd:
(a) (Exact Oracle Rate.) When ek ≡0, ΦK ≤
1 −
p
µ/L
KΦ0 for all K ≥0.
(b) (Non-Asymptotic Adversarial Inexact Stability.) For every K ≥0,
ΦK ≤

1 −1
2
rµ
L
K
Φ0 +
1
√µL
K−1
X
k=0

1 −1
2
rµ
L
K−1−k
∥ek∥2
2.
(6)
In particular, whenever ∥ek∥2 ≤ε for all k < K,
f(xK) −f∗≤ΦK ≤

1 −1
2
rµ
L
K
Φ0 + 2
µ ε2.
(7)
Proof. Fix k ≥0 and define the exact-gradient reference updates ˜xk+1 := yk −1
Lgk and
˜zk+1 := (1 −α)zk + αyk −α
µgk. Set Ak := f(yk) −f∗−
1
2L∥gk∥2
2; by L-smoothness at yk,
Ak ≥f(˜xk+1) −f∗≥0. We first verify the exact-gradient Lyapunov contraction Ak + µ
2∥˜zk+1 −
x∗∥2
2 ≤(1−α)Φk [1]. Using the identity ∥(1−α)a+αb∥2
2 = (1−α)∥a∥2
2+α∥b∥2
2−α(1−α)∥a−b∥2
2,
α2
2µ =
1
2L, and α(zk −yk) = yk −xk (which implies (1−α)zk +αyk −x∗= (yk −x∗)+ 1−α
α (yk −xk)),
µ
2 ∥˜zk+1 −x∗∥2
2 ≤µ(1 −α)
2
∥zk −x∗∥2
2 + µα
2 ∥yk −x∗∥2
2
−α⟨gk, yk −x∗⟩−(1 −α)⟨gk, yk −xk⟩+ 1
2L∥gk∥2
2.
Adding Ak = f(yk) −f∗−
1
2L∥gk∥2
2 cancels ± 1
2L∥gk∥2
2 identically. Applying µ-strong convexity
α
f(yk)−f∗−⟨gk, yk−x∗⟩+ µ
2∥yk−x∗∥2
2
 ≤0 and convexity (1−α)
f(yk)−f(xk)−⟨gk, yk−xk⟩
 ≤
0 yields
Ak + µ
2 ∥˜zk+1 −x∗∥2
2 ≤(1 −α)Φk,
(8)
3


which immediately proves Part (a) when ek ≡0.
For Part (b), evaluating L-smoothness at xk+1 = yk −1
L(gk + ek) (where the cross term
1 −L · (1/L) = 0 vanishes identically) gives f(xk+1) −f∗≤Ak + 1
2L∥ek∥2
2. If α = 1 (µ = L), (8)
forces Ak = 0 and ˜zk+1 = x∗, so zk+1 −x∗= −1
Lek and Φk+1 ≤
1
2L∥ek∥2
2 +
L
2L2 ∥ek∥2
2 =
1
L∥ek∥2
2 ≤(1 −1
2)Φk +
1
√µL∥ek∥2
2. If α ∈(0, 1), write zk+1 −x∗= (˜zk+1 −x∗) −α
µek and apply
∥u−v∥2
2 ≤(1+δ)∥u∥2
2 +(1+δ−1)∥v∥2
2 with δ :=
α
2(1−α) > 0. Since Ak ≥0, (1+δ)(1−α) = 1−α
2 ,
and α2
2µ =
1
2L,
Φk+1 ≤(1 + δ)

Ak + µ
2 ∥˜zk+1 −x∗∥2
2

+

1 + 1 + 1
δ
 1
2L∥ek∥2
2 ≤

1 −α
2

Φk + 1
αL∥ek∥2
2,
using 2 + δ−1 = 2 + 2(1−α)
α
= 2
α and
1
αL =
1
√µL. Unrolling from k = 0 to K −1 gives (6), and
summing the geometric series PK−1
j=0 (1 −α/2)j < 2/α yields
2
α√µL = 2
µ in (7).
4
Ball-Completion Reflected Resolvent and Composite Splitting
Contraction
For any proper closed convex function h : Rd →(−∞, +∞] and step size γ > 0, define its
proximal resolvent Jγ∂h(x) := proxγh(x) = arg minp∈Rd{h(p) + 1
2γ ∥p −x∥2
2} = (I + γ∂h)−1(x)
and reflected resolvent Rγ∂h := 2Jγ∂h −I [2]. For composite minimization minx∈Rd{g(x)+h(x)},
define the Peaceman–Rachford and Douglas–Rachford splitting operators
TPR := Rγ∂h ◦Rγ∇g,
TDR := 1
2
I + Rγ∂h ◦Rγ∇g
.
Theorem 4.1 (Ball-Completion Reflected Resolvent and Sharp Composite Splitting Contraction).
Let g : Rd →R be L-smooth and µ-strongly convex (0 < µ ≤L), let h : Rd →(−∞, +∞] be any
proper closed convex function (possibly nonsmooth), and fix any γ > 0. Set
c(γ) :=
1 −γ2µL
(1 + γµ)(1 + γL),
rad(γ) :=
γ(L −µ)
(1 + γµ)(1 + γL),
ρDR(γ) := max
|1 −γµ|
1 + γµ , |1 −γL|
1 + γL

.
(9)
(a) (Exact Reflected-Resolvent Ball Inclusion.) For all x, y ∈Rd,


(Rγ∇gx −Rγ∇gy) −c(γ)(x −y)


2 ≤rad(γ) ∥x −y∥2,
(10)
and consequently ∥Rγ∇gx −Rγ∇gy∥2 ≤ρDR(γ)∥x −y∥2 < ∥x −y∥2 for x ̸= y, minimized at
γ∗= (µL)−1/2 with ρDR(γ∗) =
√
L−√µ
√
L+√µ.
(b) (Sharp Non-Asymptotic Peaceman–Rachford and Douglas–Rachford Contraction.) For all
x, y ∈Rd, Rγ∂h is nonexpansive (∥Rγ∂hx −Rγ∂hy∥2 ≤∥x −y∥2), and
∥TPRx −TPRy∥2 ≤ρDR(γ) ∥x −y∥2,
∥TDRx −TDRy∥2 ≤1 + ρDR(γ)
2
∥x −y∥2. (11)
Both constants are sharp (attained for h ≡0, g(x) = µ
2∥x∥2
2 when γ ≤(µL)−1/2, and for
h = ι{0}, g(x) = L
2 ∥x∥2
2 when γ ≥(µL)−1/2).
Proof. Part (a). Put p := Jγ∇g(x), q := Jγ∇g(y), u := x −p = γ∇g(p), v := y −q = γ∇g(q),
s := x −y = (p −q) + (u −v), and r := Rγ∇gx −Rγ∇gy = (p −q) −(u −v), so p −q = s+r
2
and u −v =
s−r
2 .
If µ = L, then ∇g(p) −∇g(q) = µ(p −q), so u −v = γµ(p −q) and
r = 1−γµ
1+γµs = c(γ)s with rad(γ) = 0, verifying (10) with equality. If µ < L, ˜g(z) := g(z) −µ
2∥z∥2
2
4


is (L −µ)-smooth and convex; applying (1) to ˜g yields ⟨(∇g(p) −∇g(q)) −µ(p −q), p −q⟩≥
1
L−µ∥(∇g(p) −∇g(q)) −µ(p −q)∥2
2, which rearranges identically to
γ(L + µ)⟨u −v, p −q⟩≥γ2µL∥p −q∥2
2 + ∥u −v∥2
2.
Substituting p −q = s+r
2
and u −v = s−r
2
and multiplying by 4 gives
(1 + γµ)(1 + γL)∥r∥2
2 −2(1 −γ2µL)⟨r, s⟩+ (1 −γµ)(1 −γL)∥s∥2
2 ≤0.
Dividing by (1 + γµ)(1 + γL) and noting the exact identity c(γ)2 −rad(γ)2 = (1−γµ)(1−γL)
(1+γµ)(1+γL)
completes the square directly to ∥r −c(γ)s∥2
2 ≤rad(γ)2∥s∥2
2, proving (10). By the triangle
inequality, ∥r∥2 ≤(|c(γ)| + rad(γ))∥s∥2.
When γ2µL ≤1, c(γ) ≥0 and c(γ) + rad(γ) =
(1−γµ)(1+γL)
(1+γµ)(1+γL) = 1−γµ
1+γµ = ρDR(γ); when γ2µL ≥1, c(γ) ≤0 and −c(γ) + rad(γ) = (γL−1)(1+γµ)
(1+γµ)(1+γL) =
γL−1
γL+1 = ρDR(γ) [5]. Balancing both branches yields γ∗= (µL)−1/2.
Part (b). For p1 = Jγ∂h(x1), p2 = Jγ∂h(x2), optimality gives wi := xi −pi ∈γ∂h(pi),
so monotonicity of ∂h implies ⟨w1 −w2, p1 −p2⟩≥0. Writing Rγ∂hxi = pi −wi, we have
∥Rγ∂hx1−Rγ∂hx2∥2
2 = ∥(p1−p2)−(w1−w2)∥2
2 = ∥(p1−p2)+(w1−w2)∥2
2−4⟨w1−w2, p1−p2⟩≤
∥x1−x2∥2
2, proving nonexpansiveness of Rγ∂h. Composing with Part (a) gives ∥TPRx−TPRy∥2 ≤
ρDR(γ)∥x −y∥2, and the triangle inequality on TDR = 1
2(I + TPR) yields (11). For sharpness,
when γ ≤(µL)−1/2 choose h ≡0 (Rγ∂h = I) and g(x) = µ
2∥x∥2
2: then TPR = 1−γµ
1+γµI and
TDR =
1
1+γµI = 1+ρDR(γ)
2
I; when γ ≥(µL)−1/2 choose h = ι{0} (Jγ∂h = 0, Rγ∂h = −I) and
g(x) = L
2 ∥x∥2
2: then TPR = γL−1
γL+1I and TDR =
γL
γL+1I = 1+ρDR(γ)
2
I, attaining exact equality
in (11) across all γ > 0.
5
Bregman Mirror Descent and Initialization-Free Frank–Wolfe
Gap
Let X ⊂Rd be a nonempty closed convex set.
Theorem 5.1 (Bregman Mirror Descent and Weighted Frank–Wolfe Duality Gap Certificate). (a)
(Finite-Horizon and Anytime Bregman Mirror Descent.) Let ψ be differentiable and 1-
strongly convex with respect to a norm ∥·∥on X (dual norm ∥·∥∗), with Bregman divergence
Dψ(x, y) := ψ(x)−ψ(y)−⟨∇ψ(y), x−y⟩≥1
2∥x−y∥2. Let f : X →R be convex with subgradi-
ents gk ∈∂f(xk) obeying ∥gk∥∗≤G, and iterate xk+1 = arg minx∈X {ηk⟨gk, x⟩+ Dψ(x, xk)}
with ηk > 0 (assuming first-order optimality holds at each step). Then for any x∗∈X with
D0 := Dψ(x∗, x0) and any K ≥1, setting ¯xK :=
PK−1
k=0 ηk
−1 PK−1
k=0 ηkxk,
f(¯xK) −f(x∗) ≤D0 + 1
2
PK−1
k=0 η2
k∥gk∥2
∗
PK−1
k=0 ηk
.
(12)
In particular, when D0 > 0 and G > 0, ηk ≡
√2D0
G
√
K yields f(¯xK) −f(x∗) ≤G
p
2D0/K,
while the anytime schedule ηk =
√2D0
G
√
k+1 yields f(¯xK) −f(x∗) ≤G√2D0 (2+ln K)
4(√K+1−1)
for every
K ≥1.
(b) (Initialization-Free (k + 2)-Weighted Frank–Wolfe Primal–Dual Gap Certificate.)
Let
X ⊂Rd be compact convex and f be convex and L-smooth on X with curvature constant
Cf := supx,s∈X, γ∈(0,1]
2
γ2
f(x+γ(s−x))−f(x)−γ⟨∇f(x), s−x⟩
 ≤L diam2(X)2. Run open-
loop Frank–Wolfe: sk ∈arg mins∈X ⟨∇f(xk), s⟩, xk+1 = (1 −γk)xk + γksk with γk :=
2
k+2,
and let gFW(xk) := ⟨∇f(xk), xk −sk⟩≥f(xk) −f∗be the computable primal–dual gap.
Then for every K ≥1, f(xK) −f∗≤2Cf
K+2, and for every K ≥2,
min
⌊K/2⌋≤k<K gFW(xk) ≤2(1 + ln 2) Cf
⌈K/2⌉
≤4(1 + ln 2) Cf
K
≈6.7726 Cf
K
,
(13)
5


independently of the initial suboptimality f(x0) −f∗.
Proof. Part (a). First-order optimality of xk+1 gives ⟨ηkgk +∇ψ(xk+1)−∇ψ(xk), x∗−xk+1⟩≥0,
hence ηk⟨gk, xk −x∗⟩≤ηk⟨gk, xk −xk+1⟩+ ⟨∇ψ(xk+1) −∇ψ(xk), x∗−xk+1⟩. By the exact
Bregman three-point identity, the second term equals Dψ(x∗, xk) −Dψ(x∗, xk+1) −Dψ(xk+1, xk).
Using Dψ(xk+1, xk) ≥1
2∥xk+1 −xk∥2 and ηk⟨gk, xk −xk+1⟩−1
2∥xk+1 −xk∥2 ≤1
2η2
k∥gk∥2
∗gives
ηk(f(xk) −f(x∗)) ≤Dψ(x∗, xk) −Dψ(x∗, xk+1) + 1
2η2
k∥gk∥2
∗. Summing k = 0, . . . , K −1 and
applying Jensen’s inequality proves (12) [3]. For D0 > 0 and G > 0, substituting ηk ≡
√2D0
G
√
K
gives G
p
2D0/K; for ηk =
√2D0
G
√
k+1, integral comparison gives PK−1
k=0 (k+1)−1/2 ≥
R K+1
1
t−1/2 dt =
2(
√
K + 1 −1) and PK−1
k=0 (k + 1)−1 ≤1 + ln K, yielding the anytime rate.
Part (b). Let hk := f(xk) −f∗≥0 and gk := gFW(xk) ≥hk (by convexity of f). By
definition of Cf, every step obeys
hk+1 ≤hk −γkgk + γ2
k
2 Cf ≤(1 −γk)hk + γ2
k
2 Cf.
(14)
At k = 0, γ0 = 1 gives h1 ≤1
2Cf ≤2Cf
3 ; inductively, if hk ≤2Cf
k+2 (k ≥1), then (14) gives
hk+1 ≤
k
k+2
2Cf
k+2 +
2Cf
(k+2)2 = 2(k+1)
(k+2)2 Cf ≤2Cf
k+3 since (k +1)(k +3) = (k +2)2 −1 < (k +2)2 [6]. Now
multiply the first inequality of (14) by (k + 2) and substitute (k + 2)γk = 2 alongside hk ≤gk:
(k + 2)hk+1 −(k + 1)hk = hk + (k + 2)(hk+1 −hk) ≤hk −2gk +
2
k + 2Cf ≤−gk +
2
k + 2Cf.
For any K ≥2, set m := ⌊K/2⌋≥1 and sum from k = m to K −1:
K−1
X
k=m
gk ≤(m+1)hm−(K+1)hK +2Cf
K−1
X
k=m
1
k + 2 ≤2Cf +2Cf
Z K+1
m+1
dt
t = 2Cf

1 + ln K + 1
m + 1

,
using (m + 1)hm ≤2(m+1)
m+2 Cf ≤2Cf and hK ≥0. Since m = ⌊K/2⌋obeys K+1
m+1 ≤2 for every
K ≥2 and there are K −m = ⌈K/2⌉≥K/2 terms, dividing by ⌈K/2⌉yields (13).
6
Computational Verification and Numerical Illustrations
All four theorems were verified deterministically in IEEE-754 float64 arithmetic via the MIT-
licensed companion repository lluiseriksson/optimization-splitting-geometry (tag v1.0.0).
Across 538 structured benchmark checks (plus 4 randomized pytest suites with seeds 20261129–
20261202)—covering non-convex µ-PL (f(x) = P(x2
i +3 sin2 xi)) and strongly convex quadratics
(µ = 0.2, L = 10, d = 6, ε = 0.08), exact and adversarial inexact Nesterov trajectories, composite
Peaceman–Rachford and Douglas–Rachford splitting on g(x) + 0.3∥x∥1 across 40 proximal steps
γ ∈[0.02, 4.0], and simplex entropic mirror descent and Frank–Wolfe on ∆8 (K = 150)—Table 1
and Figures 1–2 confirm zero violations.
6


Table 1: Deterministic verification across 538 checks (pytest -q: 4/4 passed in 0.18 s). All
inequalities hold with zero violations and near-unit sharpness on extremal regimes.
Theorem
Checks
Regime Verified
Tightest Observed Ratio / Attainment
Thm. 2.1 (Co-coercivity & PL)
80
Non-convex µ-PL & κ = 50
quad., ε = 0.08
max(GD/bnd) = 0.9999; exact ε2/(2µ)
floor
Thm. 3.1 (Inexact Nesterov)
80
Exact (ε = 0) & inexact
(ε = 0.08), κ = 50
max(Φinex/bnd) = 0.9994; exact ratio
1.0000
Thm. 4.1 (Ball PR/DR Splitting)
80
Composite g(x) + 0.3∥x∥1, 40
γ-values
max(PR/ρDR) = 0.9571,
max(DR/bnd) = 0.9784
Thm. 5.1 (Mirror & Frank–Wolfe)
298
Simplex ∆8, K ≤150
max(min gFW/bnd) = 0.0792; 0 MD
violations
0
10
20
30
40
50
60
70
80
Iteration k
10−3
10−2
10−1
100
101
102
Suboptimality / Lyapunov Φk (log scale)
(a) Inexact GD vs. inexact Nesterov (μ = 0.2, L = 10, ε = 0.08)
Thm. 2.1(b) inexact GD ceiling (ε2/(2μ))
Observed inexact GD f(xk) −f *
Thm. 3.1 inexact Nesterov ceiling (2ε2/μ)
Observed inexact Nesterov Φk
0
10
20
30
40
50
60
70
80
Iteration k
10−10
10−8
10−6
10−4
10−2
100
102
Lyapunov potential Φk (log scale)
(b) Exact Nesterov acceleration vs. GD (κ = 50)
Thm. 3.1 exact Nesterov (1 −√μ/L)kΦ0
Exact Nesterov Φk (ε = 0)
Exact GD ceiling (1 −μ/L)k(f(x0) −f * )
Figure 1: (a) Inexact gradient descent (2) versus inexact Nesterov acceleration (7) under
adversarial norm-ε gradient errors (µ = 0.2, L = 10, ε = 0.08). (b) Exact Nesterov Lyapunov
contraction (1 −
p
µ/L)kΦ0 versus unaccelerated GD at κ = 50.
10−1
100
Proximal step γ (log scale)
0.60
0.65
0.70
0.75
0.80
0.85
0.90
0.95
1.00
One-step Lipschitz contraction factor
(a) Sharp ball-completion PR & DR contraction (κ = 50)
Thm. 4.1 DR ceiling (1 + ρDR(γ))/2
Empirical DR ratio (g + 0.3‖ ⋅‖1)
Thm. 4.1 PR ceiling ρDR(γ)
Empirical PR ratio (g + 0.3‖ ⋅‖1)
Optimal γ * = 1/√μL = 0.71
101
102
Iteration K (log scale)
10−4
10−3
10−2
10−1
100
101
102
Gap / suboptimality (log scale)
(b) Frank–Wolfe primal–dual gap certificate on Δ8
Thm. 5.1(b) h0-free gap ceiling 2(1 + ln 2)Cf
⌈K/2⌉
Observed 
min
⌊K/2⌋≤k<K gFW(xk)
Suboptimality ceiling 2Cf/(K + 2)
Observed f(xK) −f *
Figure 2: (a) Sharp ball-completion contraction factors ρDR(γ) (PR) and (1+ρDR(γ))/2 (DR) (11)
versus empirical ratios on composite g(x) + 0.3∥x∥1, minimized at γ∗= (µL)−1/2 ≈0.71. (b)
Initialization-free (k + 2)-weighted Frank–Wolfe primal–dual gap ceiling (13) and 2Cf/(K + 2)
suboptimality bound on ∆8.
7


7
Scope and Limitations
Three structural boundaries merit explicit note:
1. Zero-curvature (µ = 0) inexact Nesterov accumulation. Theorem 3.1 relies on µ > 0 to
keep the adversarial error ceiling bounded at 2
µε2; for merely convex (µ = 0) objectives,
Devolder–Glineur–Nesterov [4] proved that inexact Nesterov errors accumulate linearly with
K.
2. Stochastic zero-mean vs. adversarial errors.
Theorems 2.1 and 3.1 bound worst-case
deterministic/adversarial perturbations ∥ek∥2 ≤ε; zero-mean i.i.d. stochastic gradients
permit tighter variance-proportional floors scaling linearly with η rather than remaining
O(ε2/µ).
3. Linear convergence of Frank–Wolfe on polytopes. Theorem 5.1(b) establishes universal
O(1/K) primal–dual gap rates for open-loop Frank–Wolfe; achieving linear convergence
on strongly convex objectives over polytopes requires away-step or pairwise variants with
pyramidal width constants [6].
References
[1] N. Bansal and A. Gupta, Potential-function proofs for gradient methods, Theory Comput. 15 (2019),
1–32.
[2] H. H. Bauschke and P. L. Combettes, Convex Analysis and Monotone Operator Theory in Hilbert
Spaces, 2nd ed., Springer, Cham, 2017.
[3] A. Beck and M. Teboulle, Mirror descent and nonlinear projected subgradient methods for convex
optimization, Oper. Res. Lett. 31 (2003), 167–175.
[4] O. Devolder, F. Glineur, and Y. Nesterov, First-order methods of smooth convex optimization with
inexact oracle, Math. Program. 146 (2014), 37–75.
[5] P. Giselsson and S. Boyd, Linear convergence and metric selection for Douglas–Rachford splitting and
ADMM, IEEE Trans. Automat. Control 62 (2017), 532–544.
[6] M. Jaggi, Revisiting Frank–Wolfe: projection-free sparse convex optimization, Proc. ICML 28 (2013),
427–435.
[7] H. Karimi, J. Nutini, and M. Schmidt, Linear convergence of gradient and proximal-gradient methods
under the Polyak–Łojasiewicz condition, Proc. ECML PKDD (2016), 795–811.
[8] Y. Nesterov, Lectures on Convex Optimization, 2nd ed., Springer, Cham, 2018.
8
