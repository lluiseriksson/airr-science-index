# Endemic Markov Factorization, Sharp Thompson Contraction, Volterra-KL Lyapunov Laws, and Green-Kubo Perron-Centrality Control for Multigroup SIS Epidemic Networks

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-352ESGYHXQ9Y0VDJ/](https://airr.science/papers/ARR-2026-352ESGYHXQ9Y0VDJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-352ESGYHXQ9Y0VDJ/ARR-2026-352ESGYHXQ9Y0VDJ-v1.pdf](https://airr.science/papers/ARR-2026-352ESGYHXQ9Y0VDJ/ARR-2026-352ESGYHXQ9Y0VDJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-352ESGYHXQ9Y0VDJ` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** multigroup SIS epidemic models, basic reproduction number, Thompson metric, endemic Markov chain, Volterra-KL Lyapunov function, Green-Kubo variance, Perron centrality, optimal vaccination control
- **AIRR-RATING-1.4 Screening:** 3.95/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24652362](https://doi.org/10.5281/zenodo.24652362) · **ARK:** [ark:/77985/a1arr2026352esgyhxq9y0vdj.v1](https://n2t.net/ark:/77985/a1arr2026352esgyhxq9y0vdj.v1)

## How to Cite

> Lluis Eriksson (2026). Endemic Markov Factorization, Sharp Thompson Contraction, Volterra-KL Lyapunov Laws, and Green-Kubo Perron-Centrality Control for Multigroup SIS Epidemic Networks. AIRR.SCIENCE, ARR-2026-352ESGYHXQ9Y0VDJ (v1). https://airr.science/papers/ARR-2026-352ESGYHXQ9Y0VDJ/ https://doi.org/10.5281/zenodo.24652362

```bibtex
@article{arr_2026_352esgyhxq9y0vdj,
  author  = {Lluis Eriksson},
  title   = {{Endemic Markov Factorization, Sharp Thompson Contraction, Volterra-KL Lyapunov Laws, and Green-Kubo Perron-Centrality Control for Multigroup SIS Epidemic Networks}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-352ESGYHXQ9Y0VDJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-352ESGYHXQ9Y0VDJ/},
  doi     = {10.5281/zenodo.24652362},
}
```

## Abstract

We establish four self-contained, non-asymptotic structural theorems governing equilibrium geometry, spectral stability, global nonlinear Lyapunov contraction, and convex optimal vaccination control for multigroup SIS epidemic networks on [0,1]^n (n >= 2) with irreducible transmission matrix B and positive recovery rates gamma. First, we prove the global threshold dichotomy with explicit exponential extinction rate (1 - R0) gamma_min for R0 < 1, a short irreducibility proof of critical extinction at R0 = 1, a closed-form supercritical prevalence envelope B = [x^-, x^+], and sharp nonlinear Thompson-metric contraction for the endemic operator T(x)_i = (Kx)_i/(1+(Kx)_i). Second, via the row-stochastic endemic Markov matrix P* = D_{x*}^{-1} D_{1-x*} K D_{x*}, we prove exact Jacobian factorization, a two-sided spectral abscissa bracket -max_i (Bx*)_i <= alpha(J(x*)) <= -min_i (Bx*)_i < 0, positive M-matrix sensitivities, pi*-weighted conservation, and universal uniform log-elasticity bounds. Third, we prove an exact nonnegative mixing-plus-saturation dissipation identity for the endemic Volterra-KL Lyapunov functional V(x) and global exponential decay V(x(t)) <= exp(-c0 min_i (Bx*)_i t) V(x(0)). Fourth, under log-recovery control K(u) = D_{e^{-u}} K, we prove that the exact Hessian of ln R0(u) is the Green-Kubo asymptotic variance matrix of the next-generation Markov chain Q(u), establish convexity via L2(p)-contractivity, and derive the equalized Perron-centrality-per-cost KKT optimality law and closed-form R0 floor.

## Full Text

Endemic Markov Factorization, Sharp Thompson
Contraction, Volterra–KL Lyapunov Laws, and
Green–Kubo Perron-Centrality Control for
Multigroup SIS Epidemic Networks
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 29, 2026
Abstract
We establish four self-contained, non-asymptotic structural theorems governing equi-
librium geometry, spectral stability, global nonlinear Lyapunov contraction, and convex
optimal vaccination control for multigroup Susceptible–Infected–Susceptible (SIS) epidemic
networks ˙x = (1n −x) ◦(Bx) −Dγx on [0, 1]n (n ≥2) with irreducible nonnegative trans-
mission matrix B ∈Rn×n
≥0 , recovery rates γ ∈Rn
>0, next-generation matrix K = D−1
γ B,
and basic reproduction number R0 = ρ(K). First, we prove the global threshold dichotomy
with an explicit exponential extinction rate (1 −R0)γmin for R0 < 1, a short irreducibil-
ity proof of critical extinction at R0 = 1, a closed-form supercritical prevalence enve-
lope B = [x−, x+] for R0 > 1, and the sharp nonlinear Thompson-metric contraction law
dT (T(x), T(y)) ≤ln
edT (x,y)/(1 −α + αedT (x,y))

≤(1 −α)dT (x, y) on B for the endemic
fixed-point operator T(x)i = (Kx)i/(1 + (Kx)i). Second, introducing the row-stochastic
endemic Markov matrix P ∗= D−1
x∗D1−x∗KDx∗with stationary distribution π∗, we prove
the exact Jacobian similarity D−1
x∗J(x∗)Dx∗= −Dγ/(1−x∗)(In −D1−x∗P ∗), derive the ex-
act two-sided spectral abscissa bracket −maxi(Bx∗)i ≤α(J(x∗)) ≤−mini(Bx∗)i < 0,
and establish positive M-matrix intervention sensitivities, an exact π∗-weighted conser-
vation identity, and universal uniform log-elasticity bounds.
Third, we prove that the
endemic Volterra–KL Lyapunov functional V (x) = Pn
i=1
π∗
i
γi ( xi
x∗
i −1 −ln xi
x∗
i ) satisfies an
exact nonnegative mixing-plus-saturation dissipation identity and decays globally exponen-
tially as V (x(t)) ≤exp(−c0 mini(Bx∗)i t) V (x(0)) from every x(0) ∈(0, 1]n. Fourth, under
log-recovery control K(u) = De−uK, we prove that the exact Hessian of ln R0(u) is the
symmetric part of the Green–Kubo asymptotic variance matrix Dp(2Z −In + 1np⊤) of the
next-generation Markov chain Q(u), establish its positive semidefiniteness in one line via
L2(p)-contractivity (∥y∥2
p −∥Qy∥2
p ≥0), and derive the equalized Perron-centrality-per-cost
KKT optimality law and closed-form R0 lower bound. All four theorems are verified across
270 randomized network instances with zero bound violations.
Keywords: multigroup SIS epidemic models, basic reproduction number, Thompson metric,
endemic Markov chain, Volterra–KL Lyapunov function, Green–Kubo variance, Perron centrality,
optimal vaccination control.
MSC 2020: 34D23, 92D30, 15B48, 60J10, 90C25.
1
Introduction
Heterogeneous multigroup Susceptible–Infected–Susceptible (SIS) epidemic networks provide
a foundational model of persistent contagion on weighted directed graphs [1, 4, 5, 8]. Given
n ≥2 coupled subpopulations with infection prevalences xi(t) ∈[0, 1], nonnegative transmission
1
AIRR.SCIENCE  ·  ARR-2026-352ESGYHXQ9Y0VDJ v1  [math.DS]  29 Nov 2026


rates B = (Bij) ∈Rn×n
≥0 , and strictly positive recovery rates γ = (γ1, . . . , γn)⊤∈Rn
>0, the
deterministic mean-field dynamics evolve according to
˙xi = (1 −xi)
n
X
j=1
Bijxj −γixi,
i ∈[n] := {1, . . . , n},
(1)
or in vector form ˙x = (1n −x) ◦(Bx) −Dγx, where ◦denotes the Hadamard product and
Dz := diag(z1, . . . , zn). Defining the next-generation matrix K := D−1
γ B ∈Rn×n
≥0
and the basic
reproduction number R0 := ρ(K) [2, 3], the classical Lajmanovich–Yorke theorem [1] shows that
when B is irreducible, the disease-free equilibrium 0 is globally asymptotically stable for R0 ≤1,
whereas a unique endemic equilibrium x∗∈(0, 1)n is globally asymptotically stable on (0, 1]n for
R0 > 1.
Despite extensive qualitative theory [1, 4, 7, 8], four quantitative non-asymptotic questions
have lacked a unified, elementary, closed-form treatment:
1. Sharp nonlinear contraction and endemic localization: What explicit closed-form or-
der box B = [x−, x+] ⊂(0, 1)n traps x∗in terms of (R0, w), and what is the sharp
nonlinear Thompson-metric contraction constant of the endemic fixed-point operator
T(x)i = (Kx)i/(1 + (Kx)i) on B?
2. Endemic spectral abscissa and policy sensitivity: How does the Jacobian J(x∗) factorize
through an intrinsic row-stochastic Markov chain P ∗at the endemic equilibrium, what
sharp two-sided bounds trap the local exponential convergence rate α(J(x∗)), and what
exact conservation and log-elasticity laws govern equilibrium responses to recovery or
transmission interventions?
3. Global non-asymptotic exponential decay of the full nonlinear flow: Does the nonlinear
ODE (1) admit an explicit global Lyapunov functional V (x) whose dissipation decomposes
into exact nonnegative Markov mixing and logistic saturation terms and yields an explicit
initial-condition-dependent exponential decay rate from every initial state x(0) ∈(0, 1]n?
4. Second-order geometry of R0 under resource-constrained control: When log-recovery in-
terventions shift γi 7→γieui (so K(u) = De−uK) [6, 9], what exact spectral object equals
the Hessian ∇2 ln R0(u), and what closed-form optimality condition and universal lower
bound govern budget-constrained R0 minimization?
Standing Assumptions and Notation
Throughout, n ≥2, B ∈Rn×n
≥0
is irreducible, γ ∈Rn
>0, and K := D−1
γ B is therefore nonnegative
and irreducible with R0 := ρ(K) > 0. By the Perron–Frobenius theorem [10], R0 is a simple
eigenvalue of K with strictly positive left and right eigenvectors v, w ∈Rn
>0 (v⊤K = R0v⊤,
Kw = R0w), normalized uniquely by ∥w∥∞= maxi wi = 1 and ⟨v, w⟩= 1. We write wmin :=
mini wi ∈(0, 1] and γmin := mini γi > 0. On Rn
>0, Thompson’s part metric [11, 12] is dT (x, y) :=
maxi∈[n] | ln(xi/yi)|. We use D1−x := diag(1 −x1, . . . , 1 −xn) and write ϕ(z) := z −1 −ln z ≥0
for z > 0. Notice that [0, 1]n is positively invariant under (1): at xi = 0, ˙xi = (Bx)i ≥0, while
at xi = 1, ˙xi = −γi < 0.
2
Global Threshold Dichotomy, Endemic Envelope, and Sharp
Thompson Contraction
Positive equilibria x ∈(0, 1)n of (1) satisfy (1 −xi)(Kx)i = xi, which is algebraically equivalent
to the fixed-point equation x = T(x) for the monotone operator T : Rn
≥0 →[0, 1)n (mapping
2


Rn
>0 into (0, 1)n) defined by
T(x)i :=
(Kx)i
1 + (Kx)i
,
i ∈[n].
(2)
Theorem 2.1 (Global Dichotomy, Endemic Envelope, and Sharp Thompson Contraction).
Let B ∈Rn×n
≥0
be irreducible, γ ∈Rn
>0, K = D−1
γ B, and R0 = ρ(K) with normalized Perron
eigenvectors v, w ∈Rn
>0 (∥w∥∞= 1, ⟨v, w⟩= 1).
(a) Subcritical exponential extinction and critical extinction.
Define Lv(x) :=
Pn
i=1
vi
γi xi. Along every trajectory x(t) ∈[0, 1]n of (1),
˙Lv(x) = −(1 −R0)⟨v, x⟩−
n
X
i=1
vixi(Kx)i.
(3)
In particular, if R0 < 1, then Lv(x(t)) ≤e−(1−R0)γmint Lv(x(0)) for all t ≥0. If R0 = 1,
then x(t) →0 as t →∞for every x(0) ∈[0, 1]n.
(b) Supercritical endemic envelope and nonlinear Thompson contraction. Assume
R0 > 1, and define the order box B := {x ∈Rn : x−≤x ≤x+} ⊂(0, 1)n by
x−
i :=

1 −1
R0

wi,
x+
i := min

1 −1
R0
 wi
wmin
,
(K1n)i
1 + (K1n)i

,
i ∈[n].
(4)
Set α := mini∈[n] x−
i = (1 −R−1
0 )wmin ∈(0, 1). Then T(B) ⊆B, and for all x, y ∈B,
dT (T(x), T(y)) ≤ln
edT (x,y)
1 −α + αedT (x,y) ≤(1 −α) dT (x, y).
(5)
Consequently, T has a unique fixed point x∗∈Rn
>0, which satisfies x−≤x∗≤x+ and is
the unique nonzero equilibrium of (1) in [0, 1]n.
Proof. (a) Differentiating Lv(x) along (1) and using v⊤K = R0v⊤gives
˙Lv(x) =
n
X
i=1
vi
γi
(1 −xi)(Bx)i −γixi

= v⊤Kx −v⊤x −
n
X
i=1
vixi(Kx)i = −(1 −R0)⟨v, x⟩−
n
X
i=1
vixi(Kx)i.
When R0 < 1, ⟨v, x⟩= P
i γi vi
γi xi ≥γminLv(x) yields ˙Lv(x) ≤−(1 −R0)γminLv(x), and
Gr¨onwall’s inequality gives exponential decay. When R0 = 1, ˙Lv(x) = −P
i vixi(Kx)i ≤0 on
the compact positively invariant set [0, 1]n. By LaSalle’s invariance principle, the ω-limit set Ω
of any trajectory is a nonempty positively invariant subset of E := {x ∈[0, 1]n : xi(Kx)i = 0 ∀i}.
Suppose for contradiction that some x(0) ∈Ωis nonzero, and let S := supp(x(0)) ̸= ∅. Since K
is irreducible and n ≥2, every row of K is nonzero; hence S ̸= [n] (otherwise xi(0)(Kx(0))i > 0
for all i). By irreducibility of B, there exist k /∈S and j ∈S with Bkj > 0 (thus Kkj > 0). Then
xj(0) > 0 and ˙xk(0) = (Bx(0))k ≥Bkjxj(0) > 0, so for sufficiently small t > 0 both xk(t) > 0
and xj(t) > 0, whence xk(t)(Kx(t))k ≥Kkjxk(t)xj(t) > 0, contradicting positive invariance of
Ω⊆E. Hence Ω= {0} and x(t) →0.
(b) Note that x−
i ≤x+
i because wmin ≤1 and Kx−= (R0 −1)w ≤(R0 −1)1n, while more
directly T(x−)i =
(R0−1)wi
1+(R0−1)wi ≥(R0−1)wi
1+(R0−1) = x−
i (as wi ≤1) and T(x−)i ≤T(1n)i =
(K1n)i
1+(K1n)i (as
x−≤1n), confirming x−≤x+. Since T is entrywise nondecreasing on Rn
≥0, for every x ∈B
3


we have T(x) ≥T(x−) ≥x−. Likewise, letting ˜x+ := (1 −R−1
0 )(w/wmin), we have x ≤˜x+ and
x ≤1n, so
T(x)i ≤T(˜x+)i =
(R0 −1)wi/wmin
1 + (R0 −1)wi/wmin
≤(R0 −1)wi/wmin
1 + (R0 −1)
= ˜x+
i
(using wi/wmin ≥1) and T(x)i ≤T(1n)i =
(K1n)i
1+(K1n)i . Thus T(B) ⊆B.
Now let x, y ∈B and set d := dT (x, y) ≥0. Then x ≤edy, so (Kx)i ≤ed(Ky)i for every
i ∈[n]. Because u 7→u/(1 + u) is increasing on (0, ∞),
T(x)i
T(y)i
≤ed(Ky)i/(1 + ed(Ky)i)
(Ky)i/(1 + (Ky)i)
= ed(1 + (Ky)i)
1 + ed(Ky)i
=
ed
1 −T(y)i + T(y)ied .
Since ed ≥1, the denominator 1 −t + ted is nondecreasing in t ∈[0, 1]. As T(y)i ≥x−
i ≥α, we
obtain T(x)i/T(y)i ≤ed/(1 −α + αed). Swapping x and y and taking logarithms establishes
the first inequality in (5). By convexity of the exponential function, 1 −α + αed ≥eαd, so
ln
ed/(1 −α + αed)

≤(1 −α)d.
By the Banach fixed-point theorem on the complete metric space (B, dT ), T admits a unique
fixed point x∗∈B. To prove uniqueness among all nonzero equilibria in [0, 1]n, note first that
any nonzero equilibrium x ∈[0, 1]n \ {0} satisfies x ∈(0, 1)n: if xi = 1 then 0 = −γi < 0, and
if xi = 0 then (Bx)i = 0, propagating xj = 0 to all in-neighbors and hence to all of [n] by
irreducibility. For any two fixed points x, y ∈(0, 1)n, let λ := mini(xi/yi) > 0. If λ < 1, then
x ≥λy gives xi = T(x)i ≥T(λy)i =
λ(Ky)i
1+λ(Ky)i >
λ(Ky)i
1+(Ky)i = λyi for every i ∈[n], contradicting
the minimality of λ. Hence λ ≥1, so x ≥y, and by symmetry x = y.
Remark 2.2 (Limiting contraction factor for uniform-row-sum networks). When K1n = R01n
(w = 1n, wmin = 1), the equilibrium is uniform, x∗= (1 −R−1
0 )1n, and the exact local
contraction rate at x∗is ρ(DT(x∗)) = 1 −x∗
i = R−1
0
(Theorem 3.1(a)), matching the limit
1 −α = 1 −(1 −R−1
0 )wmin →R−1
0
as wmin →1−. Note that for any wmin < 1, T(y)i ≥
(R0−1)wmin
1+(R0−1)wmin > α strictly on B, so substituting ˜α :=
(R0−1)wmin
1+(R0−1)wmin tightens (5) slightly while
sharing the same wmin →1−limit 1 −˜α →R−1
0 .
3
Endemic Markov Factorization, Spectral Abscissa Bracket,
and Intervention Laws
For R0 > 1 with unique endemic equilibrium x∗∈(0, 1)n, define the endemic transition matrix
P ∗∈Rn×n
≥0
by
P ∗:= D−1
x∗D1−x∗KDx∗,
P ∗
ij =
(1 −x∗
i )Kijx∗
j
x∗
i
=
(1 −x∗
i )Bijx∗
j
γix∗
i
.
(6)
Because x∗
i = (1 −x∗
i )(Kx∗)i, we have (P ∗1n)i = (1−x∗
i )(Kx∗)i
x∗
i
= 1, so P ∗is an irreducible
row-stochastic Markov matrix with unique strictly positive stationary distribution π∗∈∆◦
n :=
{p ∈Rn
>0 : P
i pi = 1} satisfying (π∗)⊤P ∗= (π∗)⊤. Let
J(x∗) := D1−x∗B −diag(Bx∗+ γ)
denote the Jacobian of the SIS vector field (1) at x∗, and let α(J(x∗)) := maxλ∈σ(J(x∗)) Re(λ)
denote its spectral abscissa.
Theorem 3.1 (Endemic Markov Factorization, Spectral Bracket, and Intervention Laws).
Assume R0 > 1 with unique endemic equilibrium x∗∈(0, 1)n and endemic Markov chain
(P ∗, π∗).
4


(a) Exact Markov factorization and two-sided spectral abscissa bracket. The discrete
endemic-map Jacobian DT(x∗) and continuous-time SIS Jacobian J(x∗) satisfy
D−1
x∗DT(x∗)Dx∗= D1−x∗P ∗,
1 −x∗
max ≤ρ
DT(x∗)

≤1 −x∗
min < 1,
(7)
D−1
x∗J(x∗)Dx∗= −Dγ/(1−x∗)
In −D1−x∗P ∗
.
(8)
Moreover, the spectral abscissa of J(x∗) obeys the exact hazard-rate bracket
−max
i∈[n](Bx∗)i ≤α
J(x∗)

≤−min
i∈[n](Bx∗)i < 0,
(9)
where (Bx∗)i = γix∗
i /(1 −x∗
i ) > 0.
(b) Positive M-matrix intervention law, π∗-conservation, and log-elasticity bounds.
On the supercritical irreducible domain D+ := {(B, γ) ∈Rn×n
≥0 ×Rn
>0 : B irreducible, R0(D−1
γ B) >
1} (relatively open in Rn×n
≥0
× Rn
>0), the equilibrium map (B, γ) 7→x∗admits a local C∞
extension to an open neighborhood in Rn×n ×Rn
>0 around every point of D+, with entrywise
strictly positive inverse (−J(x∗))−1 > 0. Under any infinitesimal perturbation (δB, δγ)
(setting δ ln x∗:= D−1
x∗δx∗and δ ln γ := D−1
γ δγ), the first-order log-prevalence response
satisfies
δ ln x∗=
In −D1−x∗P ∗−1D1−x∗D−1
Bx∗(δB)x∗−δ ln γ

,
(10)
together with the exact π∗-weighted conservation identity
n
X
i=1
π∗
i x∗
i (P ∗δ ln x∗)i =
n
X
i=1
π∗
i (1 −x∗
i )
(δBx∗)i
(Bx∗)i
−δ ln γi

.
(11)
In particular, for a uniform proportional recovery increase (δ ln γ = 1n, δB = 0) or uniform
proportional transmission scaling (δB = B, δ ln γ = 0; equivalently, the negative response
to a uniform transmission cut δB = −B), every patch satisfies the exact log-elasticity
bounds
1 −x∗
max
x∗max
≤−∂ln x∗
i
∂ln γunif
=
∂ln x∗
i
∂ln Bunif
≤1 −x∗
min
x∗
min
∀i ∈[n].
(12)
Proof. (a) Since
∂
∂u
u
1+u

=
1
(1+u)2 and 1 + (Kx∗)i =
1
1−x∗
i , we have DT(x∗) = D2
1−x∗K, so
D−1
x∗DT(x∗)Dx∗= D1−x∗(D−1
x∗D1−x∗KDx∗) = D1−x∗P ∗.
Because D1−x∗P ∗is nonnegative
irreducible with row sums (D1−x∗P ∗1n)i = 1 −x∗
i , Collatz–Wielandt bounds on ρ(D1−x∗P ∗)
immediately prove (7).
For J(x∗), the equilibrium identity (Bx∗)i = γix∗
i
1−x∗
i implies (Bx∗)i + γi =
γi
1−x∗
i . Hence
D−1
x∗J(x∗)Dx∗= D−1
x∗D1−x∗DγKDx∗−Dγ/(1−x∗)
= DγP ∗−Dγ/(1−x∗) = −Dγ/(1−x∗)
In −D1−x∗P ∗
,
proving (8). Let M := D−1
x∗J(x∗)Dx∗. Its off-diagonal entries are γiP ∗
ij ≥0, so M is an irreducible
Metzler matrix, and choosing c > maxi
γi
1−x∗
i makes M + cIn nonnegative and irreducible with
row sums
(M + cIn)1n

i = c −
γi
1 −x∗
i
1 −(1 −x∗
i )

= c −γix∗
i
1 −x∗
i
= c −(Bx∗)i.
By Perron–Frobenius / Collatz–Wielandt bounds on the nonnegative irreducible matrix M + cIn,
its spectral radius ρ(M +cIn) = α(M)+c = α(J(x∗))+c lies in [c−maxi(Bx∗)i, c−mini(Bx∗)i].
Subtracting c establishes (9).
(b) The defining map G(x, B, γ) := (1n −x) ◦(Bx) −Dγx is C∞on the open ambient
space Rn × Rn×n × Rn
>0. At any (B, γ) ∈D+ with unique positive equilibrium x∗∈(0, 1)n,
5


∂xG(x∗, B, γ) = J(x∗) is invertible by (9), so the implicit function theorem yields open neigh-
borhoods U ⊂Rn×n × Rn
>0 of (B, γ) and W ⊂(0, 1)n of x∗together with a unique C∞solution
branch ˜x∗: U →W solving G(˜x∗(B′, γ′), B′, γ′) = 0. To verify that ˜x∗coincides with the
global endemic equilibrium x∗on U ∩D+ near (B, γ) (including along boundary faces where
some Bij = 0), observe that x∗is continuous on D+: for any sequence (B(k), γ(k)) →(B, γ)
in D+, compactness of [0, 1]n ensures every subsequence of x∗(B(k), γ(k)) has a further sub-
sequence converging to some ¯x ∈[0, 1]n.
Since R0(K) > 1 is a simple eigenvalue of the
irreducible matrix K = D−1
γ B, both R0(K(k)) →R0(K) > 1 and the normalized Perron eigen-
vector w(K(k)) →w(K) ∈Rn
>0 vary continuously, so the lower bound (4) passes to the limit
¯x ≥(1 −R0(K)−1)w(K) > 0. By continuity of G, G(¯x, B, γ) = 0, hence ¯x = x∗(B, γ) by
uniqueness in Theorem 2.1(b). Thus x∗(B′, γ′) ∈W for all (B′, γ′) ∈D+ sufficiently close
to (B, γ), forcing x∗(B′, γ′) = ˜x∗(B′, γ′) there.
Because ρ(D1−x∗P ∗) ≤1 −x∗
min < 1 and
P ∗is irreducible, the Neumann series (In −D1−x∗P ∗)−1 = P∞
k=0(D1−x∗P ∗)k converges and
is entrywise strictly positive, whence (−J(x∗))−1 = Dx∗(In −D1−x∗P ∗)−1D(1−x∗)/γD−1
x∗>
0. Differentiating G(x∗, B, γ) = 0 gives −J(x∗)δx∗= D1−x∗(δB)x∗−Dx∗δγ. Substituting
−J(x∗)δx∗= Dx∗Dγ/(1−x∗)(In −D1−x∗P ∗)δ ln x∗and left-multiplying by D(1−x∗)/γD−1
x∗(using
(1−x∗
i )2
γix∗
i
=
1−x∗
i
(Bx∗)i ) yields
In −D1−x∗P ∗
δ ln x∗= D1−x∗D−1
Bx∗(δB)x∗−δ ln γ

,
(13)
which inverts to (10).
Left-multiplying (13) by (π∗)⊤and using (π∗)⊤(In −D1−x∗P ∗) =
(π∗)⊤(In −P ∗) + (π∗)⊤Dx∗P ∗= (π∗)⊤Dx∗P ∗proves (11). Finally, since (In −D1−x∗P ∗)1n =
1n −(1n −x∗) = x∗, we have (In −D1−x∗P ∗)−1x∗= 1n. Because x∗
min ≤x∗
j ≤x∗
max implies
1 −x∗
max
x∗max
x∗≤1n −x∗≤1 −x∗
min
x∗
min
x∗
entrywise, multiplying by the entrywise positive matrix (In −D1−x∗P ∗)−1 proves (12).
4
Global Endemic Volterra–KL Lyapunov Contraction
For R0 > 1 with endemic Markov chain (P ∗, π∗), define the endemic Volterra–KL Lyapunov
functional on (0, 1]n by
V (x) :=
n
X
i=1
π∗
i
γi
ϕ
 xi
x∗
i

=
n
X
i=1
π∗
i
γi
 xi
x∗
i
−1 −ln xi
x∗
i

≥0.
(14)
Theorem 4.1 (Volterra–KL Dissipation Decomposition and Global Exponential Decay). Assume
R0 > 1 with unique endemic equilibrium x∗∈(0, 1)n and endemic Markov chain (P ∗, π∗).
(a) Exact mixing-plus-saturation dissipation identity. For every x ∈(0, 1]n, setting
zi := xi/x∗
i > 0, the time derivative of V along (1) satisfies
˙V (x) = −
n
X
i,j=1
π∗
i P ∗
ij ϕ
zj
zi

−
n
X
i=1
π∗
i
x∗
i
1 −x∗
i
(zi −1)2
zi
(P ∗z)i ≤0,
(15)
with ˙V (x) = 0 on (0, 1]n if and only if x = x∗.
(b) Global non-asymptotic exponential contraction. For every c ∈(0, 1], the com-
pact order box Cc := {x ∈[0, 1]n : cx∗≤x ≤1n} ⊂(0, 1]n is positively invari-
ant under (1). Consequently, for every initial condition x(0) ∈(0, 1]n, setting c0 :=
min

1, minj∈[n](xj(0)/x∗
j)
	
∈(0, 1], the trajectory x(t) satisfies
V (x(t)) ≤exp

−c0 min
i∈[n](Bx∗)i · t

V (x(0))
∀t ≥0.
(16)
6


Proof. (a) Using γix∗
i = (1 −x∗
i )(Bx∗)i and (Bx)i/(Bx∗)i = (P ∗z)i, we rewrite the normalized
vector field as
˙xi
γix∗
i
= 1 −xi
1 −x∗
i
(P ∗z)i −zi =
(P ∗z)i −zi

−x∗
i (zi −1)
1 −x∗
i
(P ∗z)i.
Multiplying by π∗
i (1 −z−1
i
) = π∗
i
zi−1
zi
and summing over i ∈[n] gives
˙V (x) =
n
X
i,j=1
π∗
i P ∗
ij

zj −zi −zj
zi
+ 1

−
n
X
i=1
π∗
i
x∗
i
1 −x∗
i
(zi −1)2
zi
(P ∗z)i.
Because (π∗)⊤P ∗= (π∗)⊤and P ∗1n = 1n, both P
i,j π∗
i P ∗
ij(zj−zi) = 0 and P
i,j π∗
i P ∗
ij ln(zj/zi) =
0 vanish identically. Adding the latter vanishing sum transforms 1 −zj/zi into 1 −zj/zi +
ln(zj/zi) = −ϕ(zj/zi), establishing (15). Both sums in (15) are nonnegative; if ˙V (x) = 0, then
(zi −1)2(P ∗z)i = 0 for all i ∈[n], and since (P ∗z)i > 0 (as z > 0 and P ∗is row-stochastic), this
forces zi = 1 for all i, i.e., x = x∗.
(b) Fix c ∈(0, 1] and consider any boundary point x ∈Cc where xi = cx∗
i for some i ∈[n].
Because x ≥cx∗entrywise and B ≥0, we have (Bx)i ≥c(Bx∗)i = c γix∗
i
1−x∗
i , so
˙xi = (1 −cx∗
i )(Bx)i −γicx∗
i ≥c
(1 −cx∗
i ) −(1 −x∗
i )

(Bx∗)i = c(1 −c)x∗
i (Bx∗)i ≥0.
At the upper boundary xi = 1, ˙xi = −γi < 0. By standard flow invariance for locally Lipschitz
ODEs (Nagumo’s condition on the compact box [cx∗, 1n]), Cc is positively invariant. Hence for
any x(0) ∈(0, 1]n, we have zj(t) ≥c0 for all j ∈[n] and t ≥0, so (P ∗z(t))i ≥c0 for all i ∈[n].
Moreover, for every z > 0,
(z −1)2
z
−ϕ(z) =

z −2 + 1
z

−(z −1 −ln z) = 1
z −1 −ln
1
z

= ϕ
1
z

≥0,
so (zi−1)2
zi
≥ϕ(zi) universally. Dropping the nonnegative mixing term in (15) yields
˙V (x(t)) ≤−c0
n
X
i=1
π∗
i
x∗
i
1 −x∗
i
ϕ(zi(t)) = −c0
n
X
i=1
(Bx∗)i
π∗
i
γi
ϕ(zi(t)) ≤−

c0 min
i∈[n](Bx∗)i

V (x(t)).
Integrating by Gr¨onwall’s inequality proves (16).
5
Green–Kubo Hessian of ln R0(u) and Convex Perron-Centrality
Control
Consider log-recovery (or vaccination) control u ∈Rn acting diagonally on recovery rates via
γi(u) := γieui, which yields the controlled next-generation matrix K(u) := De−uK and controlled
reproduction number R0(u) := ρ(K(u)) > 0. Let v(u), w(u) ∈Rn
>0 be the positive left and
right Perron eigenvectors of K(u) normalized by ⟨v(u), w(u)⟩= 1, define the Perron centrality
distribution
pi(u) := vi(u)wi(u) > 0,
n
X
i=1
pi(u) = 1,
and define the next-generation Markov chain
Q(u) :=
1
R0(u)D−1
w(u)K(u)Dw(u),
(17)
which is irreducible and row-stochastic with unique stationary distribution p(u)⊤Q(u) = p(u)⊤.
Because 1 is a simple eigenvalue of Q(u), the matrix In −Q(u) + 1np(u)⊤is invertible (even
7


when Q(u) is periodic), and the group inverse Z(u) := (In −Q(u))# (obtained by subtracting
the rank-one projection 1np(u)⊤from the Kemeny–Snell fundamental matrix) is well defined by
Z(u) :=
In −Q(u) + 1np(u)⊤−1 −1np(u)⊤.
(18)
Theorem 5.1 (Green–Kubo Hessian of ln R0(u) and Perron-Centrality Optimal Control). Let
B ∈Rn×n
≥0
be irreducible, γ ∈Rn
>0, and K = D−1
γ B.
(a) Exact gradient, Green–Kubo Hessian, and convexity. The log-reproduction func-
tional ψ(u) := ln R0(u) is C∞and convex on Rn, with exact first and second derivatives
∇ψ(u) = −p(u),
(19)
h⊤∇2ψ(u) h = ˜h⊤Dp(u)
2Z(u) −In
˜h = ∥y∥2
L2(p(u)) −∥Q(u)y∥2
L2(p(u)) ≥0,
(20)
for every h ∈Rn, where ˜h := h −⟨p(u), h⟩1n, y := Z(u)˜h, and ∥z∥2
L2(p) := Pn
i=1 piz2
i . In
particular, ∇2ψ(u) is the symmetric part of the Green–Kubo asymptotic variance matrix
Dp(u)(2Z(u)−In +1np(u)⊤) of Q(u), has nullspace containing R1n, and is strictly positive
definite on (R1n)⊥whenever B ∈Rn×n
>0 .
(b) Equalized Perron-centrality KKT law and universal R0 floor. For any positive
patch costs c ∈Rn
>0 and budget Bbud > 0, minimizing R0(u) over U := {u ∈Rn
≥0 :
Pn
i=1 ciui ≤Bbud} is a convex program admitting an optimal allocation u∗∈U character-
ized by the necessary and sufficient KKT conditions: there exists λ∗> 0 such that
pi(u∗)
ci
= λ∗
(∀i with u∗
i > 0),
pi(u∗)
ci
≤λ∗
(∀i with u∗
i = 0),
n
X
i=1
ciu∗
i = Bbud.
(21)
Moreover, every feasible allocation u ∈U satisfies the universal lower bound
R0(u) ≥R0(0) exp
 
−
n
X
i=1
pi(0) ui
!
≥R0(0) exp

−

max
i∈[n]
pi(0)
ci

Bbud

.
(22)
Proof. (a) Fix u0 ∈Rn and direction h ∈Rn.
Because R0(u0) is a simple eigenvalue of
K(u0) = De−u0K, the curve t 7→(R0(u0 +th), v(u0 +th), w(u0 +th)) is C∞near t = 0 under the
local scalar gauge ⟨v(u0), w(u0 + th)⟩= 1 and ⟨v(u0 + th), w(u0 + th)⟩= 1 (which uniquely fixes
the eigenvector scaling along u0 + th and yields v(u0)⊤˙w(u0) = 0 at t = 0). Writing derivatives
with respect to t at t = 0 with overdots and suppressing the argument u0, differentiating
K(u0 + th)w(u0 + th) = eψ(u0+th)w(u0 + th) once yields
−DhKw + K ˙w = ˙ψeψw + eψ ˙w.
(23)
Left-multiplying by v⊤and using v⊤K = eψv⊤and v⊤w = 1 gives −eψv⊤Dhw = ˙ψeψ, hence
˙ψ = −⟨p, h⟩, proving (19). Imposing the gauge normalization v⊤˙w = 0 (which fixes the scaling
of w(u + th)) and setting η := D−1
w
˙w (so p⊤η = 0), multiplying (23) on the left by e−ψD−1
w
yields
(In −Q)η = −(h −⟨p, h⟩1n) = −˜h.
(24)
Check that Z in (18) satisfies (In−Q)Z = In−1np⊤and p⊤Z = 0: indeed, (In−Q+1np⊤)1n = 1n
and p⊤(In−Q+1np⊤) = p⊤, so (In−Q+1np⊤)−11n = 1n and p⊤(In−Q+1np⊤)−1 = p⊤, whence
Z1n = 0, p⊤Z = 0, and (In −Q)Z = (In −Q + 1np⊤)(In −Q + 1np⊤)−1 −1np⊤= In −1np⊤.
Since p⊤η = 0 and p⊤˜h = 0, the unique solution of (24) is η = −Z˜h = −y, where y := Z˜h as in
(20).
8


Differentiating K(u + th)w(u + th) = eψ(u+th)w(u + th) a second time at t = 0 gives
D2
hKw −2DhK ˙w + K ¨w = ( ¨ψ + ˙ψ2)eψw + 2 ˙ψeψ ˙w + eψ ¨w.
Left-multiplying by v⊤cancels v⊤K ¨w = eψv⊤¨w and v⊤˙w = 0, leaving
¨ψ = v⊤D2
hw −˙ψ2 −2e−ψv⊤DhK ˙w =
n
X
i=1
pih2
i −⟨p, h⟩2 −2p⊤DhQη.
Using P
i pih2
i −⟨p, h⟩2 = ˜h⊤Dp˜h, p⊤Qη = p⊤η = 0 (so p⊤DhQη = ˜h⊤DpQη), and Qη = η + ˜h
from (24), we obtain
¨ψ = ˜h⊤Dp˜h −2˜h⊤Dp(η + ˜h) = 2˜h⊤Dpy −˜h⊤Dp˜h = ˜h⊤Dp(2Z −In)˜h.
Since ˜h = (In −Q)y, this rewrites identically as
¨ψ = ⟨y −Qy, 2y −(y −Qy)⟩L2(p) = ⟨y −Qy, y + Qy⟩L2(p) = ∥y∥2
L2(p) −∥Qy∥2
L2(p).
By Jensen’s inequality on each row of the stochastic matrix Q and p⊤Q = p⊤,
∥Qy∥2
L2(p) =
n
X
i=1
pi


n
X
j=1
Qijyj


2
≤
n
X
i=1
pi
n
X
j=1
Qijy2
j =
n
X
j=1
pjy2
j = ∥y∥2
L2(p),
proving ¨ψ ≥0 and hence convexity of ψ on Rn. Note also that ˜h = (In −1np⊤)h, and since both
p⊤Z = 0 and Z1n = 0, we have ˜h⊤Dp(2Z −In)˜h = h⊤Dp(2Z −In + 1np⊤)h, so ∇2ψ(u0) is the
symmetric part of Dp(2Z −In + 1np⊤). If B > 0, then Qij > 0 for all i, j; equality in Jensen’s
inequality forces y to be constant across [n], whence p⊤y = 0 forces y = 0, ˜h = (In −Q)y = 0,
and h ∈R1n.
(b) Minimizing R0(u) over the compact polytope U is equivalent to minimizing the smooth
convex function ψ(u) = ln R0(u) over U. Slater’s condition holds trivially (Bbud > 0), so
the KKT conditions are necessary and sufficient for global optimality: there exist λ∗≥0
and µi ≥0 such that −pi(u∗) + λ∗ci −µi = 0 and µiu∗
i = 0. Since pi(u∗) > 0 and ci > 0,
λ∗= (pi(u∗) + µi)/ci > 0 strictly, forcing the budget constraint to bind (P
i ciu∗
i = Bbud) and
giving (21). Finally, convexity of ψ with ∇ψ(0) = −p(0) yields ψ(u) ≥ψ(0) −⟨p(0), u⟩for all
u ∈Rn; for u ∈U, P
i pi(0)ui = P
i
pi(0)
ci (ciui) ≤(maxi
pi(0)
ci )Bbud, and exponentiating proves
(22).
6
Computational Verification and Explicit Benchmarks
All four theorems were verified programmatically via a self-contained Python suite (sis network.py,
verify all.py, and test sis network.py; four automated unit tests passing in 1.52 s) across
270 deterministic randomized network instances using NumPy default rng streams.
 Theorem 2.1 suite (seed 202631, 75 networks): Across n ∈{3, 5, 8} (25 networks
each; Braw ∼Exp(1) + 0.05, γ ∼Unif(0.5, 2.0)), each network was rescaled once to
R0 ∈(0.3, 0.85) (integrated by RK4 with ∆t = 0.01 to t = 2.0 from x0 ∼Unif(0.05, 0.95))
and once to R0 ∈(1.3, 4.0) (testing x−≤x∗≤x+ and (5) on uniform pairs in B).
Maximum violations were 0.0 across all four inequalities.
 Theorem 3.1 suite (seed 202632, 75 networks): Across n ∈{3, 5, 7} (25 networks
each; Braw ∼Exp(1) + 0.05, γ ∼Unif(0.4, 2.2), rescaled to R0 ∈(1.4, 3.8), perturbations
δB ∼N(0, 0.32), δ ln γ ∼N(0, 0.32)), the similarity identity (8) matched to 6.75 × 10−14,
the spectral abscissa bracket (9) and log-elasticity bounds (12) had 0.0 violation, central-
difference sensitivities (ε = 10−6) matched (10) to 8.92 × 10−9, and the π∗-conservation
identity (11) held to 2.00 × 10−14.
9


Table 1: Quantitative summary on trial 0 of each dimension block n ∈{3, 4, 5, 6} (seed 202634,
strictly positive B > 0 rescaled to R0 = 2.5). In every network, α(J(x∗)) ≤−mini(Bx∗)i < 0
(Theorem 3.1(a)) and tr(∇2 ln R0) > 0 (Theorem 5.1(a), strictly positive since B > 0).
Network
R0
x∗
min
x∗
max
α(J(x∗))
Bound −mini(Bx∗)i
maxi pi
tr(∇2 ln R0)
Net n3
2.5000
0.5422
0.6591
−1.3515
−1.0259
0.3615
0.4577
Net n4
2.5000
0.4320
0.6130
−1.8405
−1.2858
0.8173
0.5867
Net n5
2.5000
0.4016
0.6657
−1.5335
−1.0658
0.3264
0.5812
Net n6
2.5000
0.3247
0.7168
−1.4564
−0.7028
0.3599
0.6926
0.0
2.5
5.0
7.5
10.0
12.5
15.0
17.5
Fixed-point iteration k
10−7
10−6
10−5
10−4
10−3
10−2
10−1
100
Thompson distance dT(xk, x * )
(a) Sharp Thompson Contraction (n = 6, R0 = 2.5)
Actual dT(Tk(x0), x * )
Nonlinear bound (Thm. 2.1, α = 0.240)
Linear bound (1 −α)kd0
0.0
0.5
1.0
1.5
2.0
2.5
3.0
3.5
4.0
Time t
10−8
10−7
10−6
10−5
10−4
10−3
10−2
10−1
100
Volterra–KL functional V(x(t))
(b) Global Exponential Contraction (Theorem 4.1)
Volterra–KL Lyapunov V(x(t))
Global envelope V(x0)e−c0min(Bx * )t (rate=0.145)
Figure 1: (a) Sharp nonlinear Thompson contraction (5) of the endemic operator T vs. the
linear bound (1 −α)kd0 on a standalone n = 6, R0 = 2.5 network (fresh seed 202631, α = 0.240,
initialized at x−). (b) Global exponential contraction of the Volterra–KL functional V (x(t))
along the full nonlinear SIS ODE (1) from x0 = (0.12, 0.85, 0.20, 0.90, 0.15, 0.78) bounded by the
Theorem 4.1(b) envelope V (x0) exp(−c0 mini(Bx∗)it) (rate 0.145).
 Theorem 4.1 suite (seed 202633, 60 networks): Across n ∈{3, 5, 7} (20 networks each;
Braw ∼Exp(1) + 0.05, γ ∼Unif(0.5, 2.0), rescaled to R0 ∈(1.5, 3.5), x0 ∼Unif(0.05, 0.95),
RK4 with ∆t = 0.005 to t = 2.0), the instantaneous dissipation identity (15) held to
1.67 × 10−14 and the global exponential envelope (16) exhibited 0.0 violation.
 Theorem 5.1 suite (seed 202634, 60 networks): Looping in order over n ∈{3, 4, 5, 6}
(15 networks each; Braw ∼Exp(1) + 0.05, γ ∼Unif(0.5, 2.0), directions h ∼N(0, 0.52),
controls u ∼Unif(0, 1)), central-difference directional derivatives (ε = 10−5) matched
(19) to 1.68 × 10−10 and the Green–Kubo Hessian (20) to 3.15 × 10−5 (IEEE float64
finite-difference cancellation floor O(εmach/ε2)), minimum eigenvalues of ∇2ψ(u) satisfied
≥−6.80 × 10−16, and the convex lower bound (22) had 0.0 violation.
7
Discussion and Open Directions
The four theorems above show that two canonical Markov chains—the endemic chain (P ∗, π∗) at
x∗and the next-generation chain (Q(u), p(u))—encode the exact local stability, policy sensitivity,
global nonlinear Lyapunov contraction, and second-order convex control geometry of multigroup
SIS networks. Three natural extensions remain open:
1. Tightening the global Volterra–KL rate via mixing conductance: Theorem 4.1(b)
drops the nonnegative mixing dissipation −P
i,j π∗
i P ∗
ijϕ(zj/zi) to obtain the explicit rate
10


1.0
1.5
2.0
2.5
3.0
3.5
4.0
Basic reproduction number R0
−6
−5
−4
−3
−2
−1
0
Spectral abscissa α(J(x * ))
(a) Endemic Spectral-Abscissa Bracket (Theorem 3.1)
Theorem 3.1 bracket [−max(Bx * ), −min(Bx * )]
Exact spectral abscissa α(J(x * ))
Upper hazard floor −min
i
(Bx * )i
0.0
0.5
1.0
1.5
2.0
2.5
3.0
Total log-recovery budget B = ∑
i
ui
1
2
3
4
5
6
7
Controlled reproduction number R0(u)
(b) Convex Perron-Centrality Control (Theorem 5.1)
Uniform recovery increase (ui = B/n)
Perron-centrality optimal control u *
Theorem 5.1 floor R0(0)exp(−max
i
pi(0) B)
Epidemic threshold R0 = 1
Figure 2: (a) Exact spectral abscissa α(J(x∗)) across R0 ∈[1.1, 4.0] for a standalone n = 6
network (fresh seed 202632) tightly bracketed by [−maxi(Bx∗)i, −mini(Bx∗)i] (Theorem 3.1(a)).
(b) Budget-constrained R0(u) minimization on a heterogeneous n = 5 hub-spoke network (fresh
seed 202634, unit costs ci = 1): Perron-centrality optimal control (Theorem 5.1(b)) outperforms
uniform allocation and stays above the universal exponential floor (22).
c0 mini(Bx∗)i; incorporating a Cheeger or modified log-Sobolev constant of P ∗could
improve the global rate on heterogeneous networks where mini(Bx∗)i ≪maxi(Bx∗)i.
2. Joint transmission-and-recovery optimal control: Extending the Green–Kubo
Hessian representation (20) from diagonal recovery controls De−uK to rank-constrained
edge-weight interventions Bije−wij yields a coupled edge-space convex program whose
explicit second-order curvature remains to be characterized.
3. Higher-order simplicial and hypergraph SIS dynamics: Combining the multilinear
Birkhoff–Hopf contraction tools of nonlinear Perron–Frobenius theory with Volterra–KL
Lyapunov functionals for simplicial contagion models (where bistability occurs below
R0 = 1) is a promising direction.
Reproducibility and Data Availability
All analytical verifications, unit tests, and figure generation scripts are openly archived under
the MIT license (version v1.0.3) at:
https://github.com/lluiseriksson/sis-epidemic-markov-geometry.
References
[1] A. Lajmanovich and J. A. Yorke, “A deterministic model for gonorrhea in a nonhomogeneous
population,” Mathematical Biosciences, vol. 28, no. 3–4, pp. 221–236, 1976.
[2] O. Diekmann, J. A. P. Heesterbeek, and J. A. J. Metz, “On the definition and the compu-
tation of the basic reproduction ratio R0 in models for infectious diseases in heterogeneous
populations,” Journal of Mathematical Biology, vol. 28, no. 4, pp. 365–382, 1990.
[3] P. van den Driessche and J. Watmough, “Reproduction numbers and sub-threshold endemic
equilibria for compartmental models of disease transmission,” Mathematical Biosciences,
vol. 180, no. 1–2, pp. 29–48, 2002.
11


[4] A. Fall, A. Iggidr, G. Sallet, and J. J. Tewa, “Epidemiological models and Lyapunov
functions,” Mathematical Modelling of Natural Phenomena, vol. 2, no. 1, pp. 62–83, 2007.
[5] P. Van Mieghem, J. Omi´c, and R. Kooij, “Virus spread in networks,” IEEE/ACM Transac-
tions on Networking, vol. 17, no. 1, pp. 1–14, 2009.
[6] V. M. Preciado, M. Zargham, C. Enyioha, A. Jadbabaie, and G. J. Pappas, “Optimal
resource allocation for network protection against spreading processes,” IEEE Transactions
on Control of Network Systems, vol. 1, no. 1, pp. 99–108, 2014.
[7] A. Khanafer, T. Ba¸sar, and B. Gharesifard, “Stability of epidemic models over directed
graphs: a positive systems approach,” Automatica, vol. 74, pp. 126–134, 2016.
[8] W. Mei, S. Mohagheghi, S. Zampieri, and F. Bullo, “On the dynamics of deterministic
epidemic propagation over networks,” Annual Reviews in Control, vol. 44, pp. 116–128,
2017.
[9] S. Friedland and S. Karlin, “Some inequalities for the spectral radius of non-negative
matrices and applications,” Duke Mathematical Journal, vol. 42, no. 3, pp. 459–490, 1975.
[10] A. Berman and R. J. Plemmons, Nonnegative Matrices in the Mathematical Sciences,
Classics in Applied Mathematics, vol. 9. SIAM, 1994.
[11] A. C. Thompson, “On certain contraction mappings in a partially ordered vector space,”
Proceedings of the American Mathematical Society, vol. 14, no. 3, pp. 438–443, 1963.
[12] B. Lemmens and R. Nussbaum, Nonlinear Perron–Frobenius Theory, Cambridge Tracts in
Mathematics, vol. 189. Cambridge University Press, 2012.
12
