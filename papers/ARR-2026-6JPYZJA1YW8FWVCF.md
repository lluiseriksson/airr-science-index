# Concave Hoeffding-Bennett Cumulants, Minorized TV-Chi^2 Mixing Envelopes, and Two-Moment Stieltjes Hitting and Survival Bounds for Markov Chains

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6JPYZJA1YW8FWVCF/](https://airr.science/papers/ARR-2026-6JPYZJA1YW8FWVCF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6JPYZJA1YW8FWVCF/ARR-2026-6JPYZJA1YW8FWVCF-v1.pdf](https://airr.science/papers/ARR-2026-6JPYZJA1YW8FWVCF/ARR-2026-6JPYZJA1YW8FWVCF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6JPYZJA1YW8FWVCF` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability theory, Mathematical analysis
- **Keywords:** Freedman inequality, Hoeffding-Bennett cumulant, Doeblin minorization, Markov chain mixing, hitting times, Kemeny constant, Stieltjes moment bounds, quasi-stationary survival
- **AIRR-RATING-1.4 Screening:** 3.62/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24670979](https://doi.org/10.5281/zenodo.24670979) · **ARK:** [ark:/77985/a1arr20266jpyzja1yw8fwvcf.v1](https://n2t.net/ark:/77985/a1arr20266jpyzja1yw8fwvcf.v1)

## How to Cite

> Lluis Eriksson (2026). Concave Hoeffding-Bennett Cumulants, Minorized TV-Chi^2 Mixing Envelopes, and Two-Moment Stieltjes Hitting and Survival Bounds for Markov Chains. AIRR.SCIENCE, ARR-2026-6JPYZJA1YW8FWVCF (v1). https://airr.science/papers/ARR-2026-6JPYZJA1YW8FWVCF/ https://doi.org/10.5281/zenodo.24670979

```bibtex
@article{arr_2026_6jpyzja1yw8fwvcf,
  author  = {Lluis Eriksson},
  title   = {{Concave Hoeffding-Bennett Cumulants, Minorized TV-Chi^2 Mixing Envelopes, and Two-Moment Stieltjes Hitting and Survival Bounds for Markov Chains}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6JPYZJA1YW8FWVCF (v1)},
  url     = {https://airr.science/papers/ARR-2026-6JPYZJA1YW8FWVCF/},
  doi     = {10.5281/zenodo.24670979},
}
```

## Abstract

We establish four sharp, self-contained, non-asymptotic theorems in martingale concentration and finite-state Markov chain theory: (1) a four-line positive-series proof that the Hoeffding-Bennett log-MGF Lambda_gamma(u) is strictly increasing and strictly concave in gamma = v/b^2 >= 0, yielding a direct supermartingale proof of the Fan-Grama-Liu KL maximal inequality, an exact second-derivative integral representation of its excess over Freedman's 1975 exponent, and strict heterogeneous-variance tightening up to 1.09e8x over Freedman; (2) an exact piecewise-analytic minorized TV-chi^2 envelope Phi_alpha(chi^2) strictly dominating both spectral l_2 and Doeblin (1-alpha)^t mixing bounds whenever chi^2_t(x) > (1-alpha)^{2t} (up to 5/4 = 1.25x below their pointwise minimum); (3) an elementary quadratic-majorant two-moment Stieltjes hitting-time and Kemeny-constant enclosure using 1-step and 2-step local returns, tightening Aldous-Fill's spectral ceiling by 28.3x on a 30-node barbell; and (4) a sharp two-moment Stieltjes survival ceiling and log-convexity floor for absorbing PSD reversible chains tightening Perron-Frobenius rho^t by 3.04x.

## Full Text

Concave Hoeffding–Bennett Cumulants, Minorized
TV–χ2 Mixing Envelopes, and Two-Moment Stieltjes
Hitting and Survival Bounds for Markov Chains
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 30, 2026
Abstract
We establish four sharp, self-contained, non-asymptotic theorems in martingale concentration
and finite-state Markov chain theory. First, for the exact two-point Hoeffding–Bennett log-MGF
Λγ(u) = −γu + ln 1+γe(1+γ)u
1+γ
(γ = v/b2 > 0, u > 0), we give a four-line positive-series proof that
γ 7→Λγ(u) is strictly increasing and strictly concave on [0, ∞). This yields a direct supermartingale
proof of the Fan–Grama–Liu Kullback–Leibler maximal inequality, an exact second-derivative
integral representation of its excess over Freedman’s 1975 exponent (∆′′
γ(x) =
x
(γ+x)(1−x)), and strict
heterogeneous-variance tightening (P
i Λγi(u) < nΛ¯γ(u)) that sharpens Freedman’s bound by 777×
(homogeneous) to 1.09 × 108× (two-regime heterogeneous) at n = 100, ¯γ = 0.5, x = 0.6. Second,
for any two probability distributions satisfying the minorization floor infy p(y)/q(y) ≥α ∈[0, 1),
we prove the exact piecewise-analytic envelope dTV(p, q) ≤Φα(χ2(p∥q)) ( 1
2
p
χ2 for χ2 ≤(1 −α)2
and (1 −α)
χ2
(1−α)2+χ2 for χ2 > (1 −α)2), with exact two-point attainment; coupled to a reversible
Doeblin-minorized chain P(x, y) ≥απ(y), this strictly dominates both the Levin–Peres ℓ2 spectral
bound and the Doeblin bound (1 −α)t whenever χ2
t(x) > (1 −α)2t (up to 5/4 = 1.25× below
their pointwise minimum, e.g., 1.212× at t = 10 on C14). Third, for irreducible reversible Markov
chains with spectral interval [λn, λ2] and observable local returns P(x, x), P 2(x, x), an elementary
quadratic-majorant proof gives the exact two-moment Stieltjes hitting-time and Kemeny-constant
enclosure, tightening Aldous–Fill’s spectral ceiling by 28.3× on a 30-node two-clique barbell
(1091.593 vs. exact 1091.587 and classical 30,859). Fourth, for absorbing positive-semidefinite
reversible chains with Perron eigenvalue ρ ∈(0, 1), we prove a sharp two-moment Stieltjes survival
ceiling and log-convexity floor matching exact survival Sν(t) within 5%–7% and tightening Perron–
Frobenius ρt by 3.04× on a heterogeneous birth–death chain.
Keywords: Freedman inequality; Hoeffding–Bennett cumulant; Doeblin minorization; Markov chain
mixing; hitting times; Kemeny constant; Stieltjes moment bounds; quasi-stationary survival.
1
Introduction
Non-asymptotic bounds in stochastic processes commonly discard available second-order or structural
information: Freedman’s martingale inequality [3] linearizes the conditional-variance cumulant and
ignores both finite horizon n and variance heterogeneity [2]; Markov mixing bounds apply the spectral
ℓ2 ceiling 1
2
p
χ2 and Doeblin minorization (1 −α)t separately [7]; spectral hitting-time and Kemeny-
constant bounds rely only on the global spectral gap 1 −λ2 [1]; and absorbing-chain survival bounds
bound ⟨1, Qt1⟩π ≤ρt while ignoring observable short-time survival S(1), S(2).
Sections 2–5 prove four self-contained theorems (Theorems 2.1–5.1) that close these gaps by
elementary convex analysis, Cauchy–Schwarz optimization, and quadratic Stieltjes majorants. Section 6
reports deterministic verification benchmarks (Table 1, Figures 1–2), and Section 7 delineates scope
and open extensions.
1


2
Concave Hoeffding–Bennett Cumulants and Heterogeneous Mar-
tingale Concentration
Let (Xi, Fi)n
i=1 be a martingale difference sequence (E[Xi | Fi−1] = 0) with Xi ≤b almost surely
(b > 0), conditional variances vi := E[X2
i | Fi−1] < ∞, partial sums Sk := Pk
i=1 Xi, and predictable
quadratic variation Wk := Pk
i=1 vi. Write γi := vi/b2 ≥0 and define the two-point Hoeffding–Bennett
log-MGF [5]
Λγ(u) := −γu + ln
 
1 + γe(1+γ)u
1 + γ
!
,
γ ≥0, u > 0,
(1)
together with the binary KL divergence kl(a∥b) := a ln a
b + (1 −a) ln 1−a
1−b and Bennett’s function
h(s) := (1 + s) ln(1 + s) −s.
Theorem 2.1 (Concave Hoeffding–Bennett Cumulant and Heterogeneous Martingale Bounds). Under
the martingale hypotheses above:
(a) Strict monotonicity and strict concavity in γ. For every u > 0, the function γ 7→Λγ(u)
is strictly increasing and strictly concave on [0, ∞), with Λ0(u) = 0,
∂Λγ(u)
∂γ
=
ez −1 −z
(1 + γ)(1 + γez) > 0,
∂2Λγ(u)
∂γ2
=

1 + 2zez −e2z
+ γ

ez(z2 + 2z + 2) −2e2z
(1 + γ)2(1 + γez)2
< 0,
(2)
where z := (1 + γ)u > 0.
(b) Homogeneous KL bound and exact Freedman excess. For every t ∈(0, nb) and V > 0,
setting ¯γ := V/(nb2) and x := t/(nb) ∈(0, 1),
P

max
1≤k≤n Sk ≥t and Wn ≤V

≤exp

−n kl
¯γ + x
1 + ¯γ


¯γ
1 + ¯γ

< exp

−V
b2 h
bt
V

. (3)
Moreover, the per-step exponent excess ∆¯γ(x) := kl
 ¯γ+x
1+¯γ ∥
¯γ
1+¯γ

−¯γh(x/¯γ) satisfies the exact
integral identity and closed-form lower bound
∆¯γ(x) =
Z x
0
(x −s)s
(¯γ + s)(1 −s) ds ≥(1 −x) ln(1 −x) + x −1
2x2
¯γ + x
> 0.
(4)
(c) Strict heterogeneous-variance tightening. For any t ∈(0, nb) (with x := t/(nb)), if
deterministic conditional-variance caps vi ≤¯vi (¯γi := ¯vi/b2) are known with ¯γ := 1
n
Pn
i=1 ¯γi > 0,
then
P

max
1≤k≤n Sk ≥t

≤exp
 
−sup
u>0
 
u t
b −
n
X
i=1
Λ¯γi(u)
!!
≤exp

−n kl
¯γ + x
1 + ¯γ


¯γ
1 + ¯γ

,
(5)
with strict inequality between the two bounds whenever the profile (¯γ1, . . . , ¯γn) is non-constant.
Proof. Part (a). Differentiating (1) with respect to γ and substituting z = (1 + γ)u > 0 yields both
exact formulas in (2) directly. Since ez −1−z = P∞
k=2 zk/k! > 0, we have ∂γΛγ > 0. In the numerator
of ∂2
γΛγ, both brackets are strictly negative for all z > 0:
e2z −2zez −1 =
∞
X
k=2
2k −2k
k!
zk > 0,
2ez −(z2 + 2z + 2) =
∞
X
k=3
2
k!zk > 0,
since 2k ≥2k for all k ≥2 (strict for k ≥3). Hence ∂2
γΛγ(u) < 0 everywhere on [0, ∞).
2


Part (b). For any random variable Y ≤b with E[Y ] = 0 and E[Y 2] = v = γb2 > 0, and any
λ = u/b > 0, consider the unique quadratic Q(y) = c0 + c1y + c2y2 tangent to eλy at y0 = −γb and
equal to eλy at y = b. Because (eλy −Q(y))′′′ = λ3eλy > 0, Rolle’s theorem implies eλy −Q(y) has at
most three zeros counting multiplicity on R; since it has a double zero at y0 and a simple zero at b
and tends to +∞as y →+∞, we have eλy ≤Q(y) for all y ≤b. Taking expectations and matching
the two-point law on {−γb, b} with mean 0 and variance γb2 yields E[eλY ] ≤E[Q(Y )] = exp(Λγ(u))
(and trivially for v = 0, Y = 0 a.s. gives Λ0(u) = 0).
Thus Mk := exp
 u
b Sk −Pk
i=1 Λγi(u)

is a non-negative supermartingale with M0 = 1.
Let
τ := inf{k ≤n : Sk ≥t} ∧n. On the event E := {max1≤k≤n Sk ≥t, Wn ≤V }, we have Sτ ≥t and,
by non-negativity, monotonicity, and Jensen’s inequality for the concave function γ 7→Λγ(u),
τ
X
i=1
Λγi(u) ≤
n
X
i=1
Λγi(u) ≤n ΛWn/(nb2)(u) ≤n Λ¯γ(u).
By optional stopping, P(E) ≤E[Mτ1E] exp(−ut/b + nΛ¯γ(u)) ≤exp
−n(ux −Λ¯γ(u))

. Optimizing
over u > 0 yields the Legendre–Fenchel dual n kl
 ¯γ+x
1+¯γ ∥
¯γ
1+¯γ

(recovering [2, Thm. 2.1] via a direct
concavity proof). For (4), direct differentiation gives ∆¯γ(0) = ∆′
¯γ(0) = 0 and
∆′′
¯γ(x) =
1
(¯γ + x)(1 −x) −
1
¯γ + x =
x
(¯γ + x)(1 −x) > 0
∀x ∈(0, 1).
Integrating twice yields the integral identity in (4); bounding (¯γ + s)−1 ≥(¯γ + x)−1 and integrating
R x
0
(x−s)s
1−s ds = (1 −x) ln(1 −x) + x −1
2x2 > 0 completes (b).
Part (c). Replacing Λγi(u) ≤Λ¯γi(u) in Mτ gives the first inequality in (5); strict concavity of
Λγ(u) ensures Pn
i=1 Λ¯γi(u) < nΛ¯γ(u) for every u > 0 whenever (¯γi) is non-constant, and evaluating
at the unique finite maximizer u∗=
1
1+¯γ ln
¯γ+x
¯γ(1−x) > 0 of ux −Λ¯γ(u) gives strict dominance.
3
Minorized TV–χ2 Envelope and Spectral–Doeblin Hybrid Mixing
For probability distributions p, q on a finite state space X with q(y) > 0, let dTV(p, q) := 1
2
P
y |p(y) −
q(y)| and χ2(p∥q) := P
y q(y)
 p(y)
q(y) −1
2 (see [8] for general f-divergence inequalities under bounded
likelihood ratios). Define for α ∈[0, 1) the piecewise-analytic modulus
Φα(v) :=







1
2
√v,
0 ≤v ≤(1 −α)2,
(1 −α)
v
(1 −α)2 + v,
v > (1 −α)2.
(6)
Theorem 3.1 (Minorized TV–χ2 Envelope and Spectral–Doeblin Mixing).
(a) Sharp minorized
f-divergence envelope. If p(y) ≥α q(y) for all y ∈X (α ∈[0, 1)), then
dTV(p, q) ≤Φα
χ2(p∥q)

≤min
1
2
p
χ2(p∥q), 1 −α

,
(7)
with strict second inequality whenever χ2(p∥q) > (1 −α)2, achieving a maximum ratio of
5
4 = 1.25× below min
 1
2
p
χ2, 1 −α

at χ2 = 4(1 −α)2. Moreover, for every α ∈[0, 1) and v ≥0,
equality dTV(p, q) = Φα(v) is attained on a two-point space.
(b) Spectral–Doeblin hybrid Markov mixing. Let P be an irreducible reversible Markov chain
on a finite state space X with |X| ≥2, stationary distribution π, absolute spectral radius
λ∗:= maxj≥2 |λj| < 1, and one-step Doeblin minorization P(x, y) ≥α π(y) for all x, y ∈X
(α ∈(0, 1)). Then for every x ∈X and every integer t ≥1, setting αt := 1 −(1 −α)t and
χ2
t (x) := λ2t
∗
1−π(x)
π(x) ,
dTV
P t(x, ·), π

≤Φαt
χ2
t (x)

≤min
1
2
q
χ2
t (x), (1 −α)t

,
(8)
3


strictly improving both the Levin–Peres ℓ2 spectral bound and the Doeblin contraction bound
(1 −α)t whenever χ2
t (x) > (1 −α)2t.
Proof. Part (a). Set r(y) := p(y)/q(y) ≥α, A := {y : r(y) ≥1}, B := {y : r(y) < 1}, a := q(A),
d := dTV(p, q) ∈[0, 1 −α], and v := χ2(p∥q). If d = 0 the bound is trivial; assume d > 0 so a ∈(0, 1).
Because r(y) ≥α on B,
d =
X
y∈B
q(y)(1 −r(y)) ≤(1 −α)q(B) = (1 −α)(1 −a) =⇒a ≤1 −
d
1 −α.
Applying Cauchy–Schwarz separately on A and B yields
v =
X
y∈A
q(y)(r(y) −1)2 +
X
y∈B
q(y)(1 −r(y))2 ≥d2
a +
d2
1 −a =
d2
a(1 −a).
If d ≤1−α
2 , then a(1 −a) ≤1
4 gives v ≥4d2, i.e., d ≤1
2
√v. If d > 1−α
2 , then 1 −
d
1−α < 1
2, so
a 7→a(1 −a) is strictly increasing on
0, 1 −
d
1−α

and maximized at the right endpoint, yielding
v ≥
d2
1 −
d
1−α

d
1−α
= (1 −α)2d
1 −α −d ⇐⇒d ≤(1 −α)
v
(1 −α)2 + v,
and necessarily v > (1 −α)2. Thus d ≤Φα(v) in all cases. Writing u := v/(1 −α)2 > 1, the ratio
min( 1
2
√u,1)
u/(1+u)
is maximized at u = 4, where it equals
1
4/5 = 5
4. Exact attainment holds for v ≤(1 −α)2 at
q = ( 1
2, 1
2), r = (1 −√v, 1 + √v) (since 1 −√v ≥α), and for v > (1 −α)2 at q =
v
(1−α)2+v,
(1−α)2
(1−α)2+v

,
r =
α, 1 +
v
1−α

.
Part (b). Write P = αΠ + (1 −α)Q, where Π(x, y) = π(y) and Q is stochastic with πQ = π.
Since ΠQ = QΠ = Π, induction gives P t =
1 −(1 −α)t
Π + (1 −α)tQt, so P t(x, y) ≥αtπ(y) for all
x, y. By reversibility, χ2(P t(x, ·)∥π) = Pn
j=2 fj(x)2λ2t
j ≤λ2t
∗
1−π(x)
π(x)
= χ2
t (x) [7, Lemma 12.18]. Since
Φαt(v) is strictly increasing in v ≥0, applying (a) to (P t(x, ·), π) yields (8).
4
Two-Moment Stieltjes Hitting-Time and Kemeny-Constant En-
closures
Let P be an irreducible reversible Markov chain on X (|X| = n ≥2) with stationary distribution
π and eigenvalues 1 = λ1 > λ2 ≥· · · ≥λn ≥−1. For each state x ∈X, let τx := inf{t ≥0 : Xt =
x} be the hitting time of x, so Eπ[τx] =
1
π(x)
Pn
j=2
π(x)fj(x)2
1−λj
and Kemeny’s constant is K(P) :=
P
x∈X π(x)Eπ[τx] = Pn
j=2
1
1−λj [1]. Notice that the normalized spectral weights pj(x) := π(x)fj(x)2
1−π(x)
(j = 2, . . . , n) form a probability measure on [λn, λ2] whose first two moments are directly observable
from 1-step and 2-step local return probabilities:
mx := P(x, x) −π(x)
1 −π(x)
,
q2,x := P 2(x, x) −π(x)
1 −π(x)
,
vx := q2,x −m2
x ≥0.
(9)
Define the two-moment Stieltjes rational functional
R(c; m, v) :=
(1 −c)(c −m) + v
(1 −c)

(1 −m)(c −m) + v
.
(10)
Theorem 4.1 (Sharp Two-Moment Stieltjes Hitting-Time and Kemeny-Constant Enclosure). Let P be
an irreducible reversible Markov chain on X with non-trivial eigenvalues in [a, b] := [λn, λ2] ⊂[−1, 1).
For every state x ∈X (interpreting R(c; mx, 0) =
1
1−mx if vx = 0),
1 −π(x)
π(x)(1 −a) ≤1 −π(x)
π(x)
R(a; mx, vx) ≤Eπ[τx] ≤1 −π(x)
π(x)
R(b; mx, vx) ≤
1 −π(x)
π(x)(1 −b),
(11)
4


and summing over x ∈X weighted by π(x) yields the two-sided Kemeny-constant enclosure
X
x∈X
1 −π(x)

R(a; mx, vx) ≤K(P) ≤
X
x∈X
1 −π(x)

R(b; mx, vx).
(12)
Both middle inequalities in (11) are exact over all probability measures on [a, b] with mean mx and
variance vx, attained by two-point spectral distributions supported on {a, ηx} and {ξx, b}, respectively.
Proof. Fix a state x and let Λ ∈[a, b] have law (pj(x))n
j=2, with mean m = mx ∈[a, b] and variance
v = vx ∈[0, (b −m)(m −a)]. We need to bound E

1
1−Λ

. If v = 0, then Λ = m almost surely
and E[(1 −Λ)−1] = (1 −m)−1 = R(a; m, 0) = R(b; m, 0). Assume henceforth v > 0, which forces
a < m < b.
For the upper bound, set ξ := m −
v
b−m; since v ≤(b −m)(m −a), we have a ≤ξ < m < b < 1.
Define the quadratic polynomial
Qub(λ) :=
1
1 −λ +
(b −λ)(λ −ξ)2
(1 −λ)(1 −b)(1 −ξ)2 .
Note that Qub(λ) is indeed a polynomial of degree 2 in λ: the numerator (1−b)(1−ξ)2+(b−λ)(λ−ξ)2
vanishes at λ = 1, so (1 −λ) divides it cleanly. For every λ ∈[a, b], we have b −λ ≥0, (λ −ξ)2 ≥0,
and 1 −λ > 0, hence
1
1−λ ≤Qub(λ) identically on [a, b], with equality at λ ∈{ξ, b}. Because Qub is
quadratic, E[Qub(Λ)] depends only on (m, v) and therefore equals the expectation of Qub—and hence
of (1 −λ)−1—under the unique two-point measure supported on {ξ, b} with mean m and variance v,
which places weight wb =
v
v+(b−m)2 at b and 1 −wb at ξ:
E

1
1 −Λ

≤E[Qub(Λ)] =
wb
1 −b + 1 −wb
1 −ξ =
(1 −b)(b −m) + v
(1 −b)

(1 −m)(b −m) + v
 = R(b; m, v).
For the lower bound, set η := m +
v
m−a ∈(m, b] and define the quadratic polynomial Qlb(λ) :=
1
1−λ −
(λ−a)(λ−η)2
(1−λ)(1−a)(1−η)2 ≤
1
1−λ on [a, b] (equality at {a, η}). Its expectation equals the two-point
expectation on {a, η} with weight wa =
v
v+(m−a)2 at a, simplifying to
(1−a)(m−a)−v
(1−a)[(1−m)(m−a)−v] = R(a; m, v)
(after multiplying numerator and denominator by −1). Monotonicity relative to (1 −a)−1 and
(1 −b)−1 is immediate since
1
1−a ≤
1
1−λ ≤
1
1−b on [a, b]. Multiplying by 1−π(x)
π(x)
gives (11), and
summing π(x)Eπ[τx] over x yields (12).
5
Two-Moment Stieltjes Survival and Log-Convexity Sandwich for
Absorbing Chains
Let Q ∈RN×N
≥0
be a substochastic transition matrix on transient states T (|T | = N) that is reversible
and positive semidefinite with respect to a positive measure π (π(x)Q(x, y) = π(y)Q(y, x), Q ⪰0 in
ℓ2(π)), with Perron–Frobenius spectral radius ρ ∈(0, 1), and let τ∂:= inf{t ≥0 : Xt /∈T } denote the
absorption time upon exiting T . For the π-normalized initial distribution ν(x) = π(x)/ P
y∈T π(y), the
survival probability beyond step t is Sν(t) := Pν(τ∂> t) = ⟨1, Qt1⟩ν = PN
j=1 cjλt
j, where λj ∈[0, ρ],
cj ≥0, and PN
j=1 cj = 1.
Theorem 5.1 (Sharp Two-Moment Survival Ceiling and Log-Convexity Floor). Under the hypotheses
above, let m1 := Sν(1) > 0, m2 := Sν(2), and v := m2 −m2
1 ≥0. For every integer t ≥3:
(a) Log-convexity lower bound. The survival probability satisfies
Sν(t) ≥m1
m2
m1
t−1
≥mt
1.
(13)
5


Table 1: Quantitative comparison of Theorems 2.1–5.1 against classical baselines (SEED = 20261700;
zero violations across all verification checks).
Theorem / Setting
Benchmark Configuration
Classical Baseline
Our Sharp Bound
Tightening Gain
Thm. 2.1(b) (Hom. KL)
n = 100, ¯γ = 0.5, x = 0.6
2.46 × 10−12 (Freedman)
3.17 × 10−15 (KL)
777.0×
Thm. 2.1(c) (Het. Concave)
n = 100, ¯γ = 0.5, x = 0.6 (0.1/1.9¯γ)
2.46 × 10−12 (Freedman)
2.26 × 10−20 (Het.)
1.09 × 108× (1.40 × 105× vs. KL)
Thm. 2.1(c) (Het. Concave)
n = 100, ¯γ = 0.5, x = 0.4 (0.1/1.9¯γ)
2.50 × 10−6 (Freedman)
3.15 × 10−8 (Het.)
79.25× (11.46× vs. KL)
Thm. 3.1(b) (Hybrid Mixing)
Lazy C14 (α = 0.08), t = 10
0.4344 (min Doeb./Spec.)
0.3583 (exact 0.1671)
1.212× (max 1.25×)
Thm. 4.1 (Hitting Eπ[τ1])
30-node barbell (λ2 = 0.99906)
30,859 (Aldous–Fill)
1091.593 (exact 1091.587)
28.27× (0.0005% gap!)
Thm. 4.1 (Kemeny K(P))
30-node barbell (λ2 = 0.99906)
30,844 (Aldous–Fill)
1089.788 (exact 1089.706)
28.30× (0.0075% gap!)
Thm. 5.1 (Survival Sν(10))
Killing birth–death (N = 30, ρ = 0.961)
0.6721 (ρ10) / 0.4756 (1-mom.)
0.2228 (exact 0.2128)
3.02× / 2.13×
Thm. 5.1 (Survival Sν(20))
Killing birth–death (N = 30, ρ = 0.961)
0.4517 (ρ20) / 0.3197 (1-mom.)
0.1487 (exact 0.1392)
3.04× / 2.15×
(b) Exact two-moment Stieltjes upper bound. If m1 = ρ, then Sν(t) = ρt; otherwise (m1 < ρ),
setting ξ := ρm1−m2
ρ−m1
∈[0, m1] and wρ :=
v
v+(ρ−m1)2 ∈[0, 1),
Sν(t) ≤wρ ρt + (1 −wρ) ξt ≤m1
ρ ρt ≤ρt,
(14)
with exact attainment by the two-point spectral measure placing mass wρ at ρ and 1 −wρ at ξ.
Proof. Let X ∈[0, ρ] be a random variable with P(X = λj) = cj, so Sν(t) = E[Xt] with E[X] = m1
and E[X2] = m2.
Part (a). By H¨older’s inequality, t 7→ln E[Xt] is convex on [0, ∞). Hence for t ≥3, the secant
slope from 1 to t is at least the secant slope from 1 to 2: ln Sν(t)−ln Sν(1)
t−1
≥ln Sν(2) −ln Sν(1), yielding
Sν(t) ≥m1(m2/m1)t−1. Since m2 ≥m2
1, this improves mt
1.
Part (b). If m1 = ρ, then X = ρ a.s. and Sν(t) = ρt. Otherwise m1 < ρ, and X ≤ρ gives
m2 = E[X2] ≤ρE[X] = ρm1, so 0 ≤ξ = m1 −
v
ρ−m1 ≤m1 < ρ. Let Qt(x) be the unique quadratic
polynomial tangent to xt at x = ξ and equal to xt at x = ρ.
Since t ≥3, (xt −Qt(x))′′′ =
t(t −1)(t −2)xt−3 > 0 on (0, ∞). By Rolle’s theorem, xt −Qt(x) has at most three zeros counting
multiplicity on [0, ∞)—namely a double zero at ξ and a simple zero at ρ—and grows positively for
x > ρ. Therefore xt ≤Qt(x) identically on [0, ρ]. Taking expectations and matching the two-point
measure on {ξ, ρ} (which has mean m1, variance v, and weight wρ at ρ) gives
Sν(t) = E[Xt] ≤E[Qt(X)] = wρ ρt + (1 −wρ) ξt.
Finally, since 0 ≤ξ < ρ and t ≥3, wρρt+(1−wρ)ξt ≤(wρρ+(1−wρ)ξ)ρt−1 = m1ρt−1 = m1
ρ ρt ≤ρt.
6
Deterministic Numerical Verification and Benchmarks
All four theorems were verified in a deterministic Python suite (SEED = 20261700) passing four
automated pytest modules with zero violations across 1,000 heterogeneous variance profiles, 2,000
minorized distribution pairs, 300 random reversible Markov chains, and 500 random absorbing
PSD chains. Specifically, the two Markov benchmarks in Figure 2 and Table 1 are: (i) a 30-node
weighted barbell without self-loops consisting of two complete cliques K15 of unit edge weights
connected by a single bridge of weight 0.1; and (ii) a 30-state symmetric absorbing birth–death
matrix Q = D1/2PDirD1/2 (ν = Unif{0, . . . , 29}), where PDir is the lazy Dirichlet-boundary walk
(PDir(i, i) = 1/2, PDir(i, i ± 1) = 1/4 for i ± 1 ∈{0, . . . , 29}) and D = diag(1 −ki) has killing rates
ki = 0.02 on i < 10 and ki = 0.45 on i ≥10. Figures 1–2 and Table 1 present the benchmark results.
7
Scope, Limitations, and Concluding Remarks
Each result has explicit boundaries pointing toward natural extensions:
1. Predictable vs. deterministic variance profiles (Theorem 2.1). Theorem 2.1(c) requires
known deterministic step caps ¯vi to tighten beyond the homogeneous KL rate of [2]; when only
the aggregate sum Wn ≤V is controlled across random conditional variances, the homogeneous
KL bound (3) is sharp over worst-case constant-variance allocations.
6


0.1
0.2
0.3
0.4
0.5
0.6
0.7
Normalized deviation x = t/(nb)
10−24
10−21
10−18
10−15
10−12
10−9
10−6
10−3
100
Martingale tail upper bound
(a) Concave-Hoeffding martingale bounds (n = 100, ̄γ = 0.5)
Freedman (1975)
Homogeneous KL (FGL / Thm. 2.1)
Thm. 2.1 hetero. concave-sum (0.1/1.9 ̄γ)
0
5
10
15
20
25
30
Time step t
10−2
10−1
100
Total variation distance dTV
(b) Spectral–Doeblin hybrid mixing on C14 (α = 0.08)
Spectral ℓ2 bound 1
2√χ2
t
Doeblin bound (1 −α)t
Thm. 3.1 hybrid Φαt(χ2
t )
Exact dTV(P t(0, ⋅), π)
Figure 1: (a) Comparison of Freedman’s 1975 martingale bound, the homogeneous KL bound
(Theorem 2.1(b)), and Theorem 2.1(c)’s heterogeneous concave-sum bound (50 steps at 0.1¯γ, 50 at
1.9¯γ) for n = 100, ¯γ = 0.5. (b) Spectral ℓ2, Doeblin (1 −α)t, and Theorem 3.1(b) hybrid mixing
bounds on the Doeblin-perturbed lazy 14-cycle (α = 0.08, λ∗= 0.8744), showing 1.212× tightening
below min(spectral, Doeblin) at t = 10.
2. Multi-step Doeblin minorization (Theorem 3.1). Theorem 3.1(b) treats one-step mi-
norization P(x, y) ≥απ(y); for m-step minorization P m ≥αΠ, applying the same argument to
the blocked chain P m gives αt = 1 −(1 −α)⌊t/m⌋.
3. Reversibility and higher moments (Theorems 4.1–5.1). Theorems 4.1 and 5.1 rely on
real spectral decompositions of reversible chains (and Q ⪰0 for odd t in Theorem 5.1; for even
t ≥6, Q ⪰0 can be relaxed by applying Theorem 5.1 to Q2 ⪰0 using moments Sν(2), Sν(4)).
Incorporating k-step return moments P k(x, x) (k ≥3) via classical Chebyshev–Markov–Stieltjes
/ Gauss–Radau quadrature [4, 6] yields a convergent hierarchy of spectral enclosures.
Reproducibility and Code Availability
The complete verification suite (stochastic mixing suite.py, tests/test stochastic mixing.py,
generate figures.py, results.json) is available under the MIT License at https://github.com/
lluiseriksson/stochastic-martingale-markov-geometry.
References
[1] D. Aldous and J. A. Fill, Reversible Markov Chains and Random Walks on Graphs, unfinished
monograph, 2002 (recompiled 2014).
[2] X. Fan, I. Grama, and Q. Liu, “Exponential inequalities for martingales with applications,”
Electronic Journal of Probability, vol. 20, no. 1, pp. 1–22, 2015.
[3] D. A. Freedman, “On tail probabilities for martingales,” The Annals of Probability, vol. 3, no. 1,
pp. 100–118, 1975.
[4] G. H. Golub and G. Meurant, Matrices, Moments and Quadrature with Applications, Princeton
University Press, Princeton, NJ, 2010.
[5] W. Hoeffding, “Probability inequalities for sums of bounded random variables,” Journal of the
American Statistical Association, vol. 58, no. 301, pp. 13–30, 1963.
7


Interior node
Eπ[τ1]
Kemeny constant
K(P)
101
102
103
104
Expected steps (log scale)
(a) Two-clique barbell (N = 30): 28.3 ×  tighter ceiling
Aldous–Fill upper ( ∝(1 −λ2)−1)
Thm. 4.1 2-moment upper
Exact value
Thm. 4.1 2-moment lower
Aldous–Fill lower ( ∝(1 −λn)−1)
5
10
15
20
25
Time step t
10−3
10−2
10−1
100
Survival probability Sν(t)
(b) Absorbing birth–death survival (N = 30, 3.0 ×  tighter)
Perron–Frobenius ρt
1-moment secant (m1/ρ)ρt
Thm. 5.1 2-moment Stieltjes
Exact survival Sν(t)
Log-convex floor m1(m2/m1)t −1
Figure 2: (a) Two-clique barbell graph (N = 30, two K15 cliques linked by a weight-0.1 bridge; λ2 =
0.99906, λn = −0.07758): Theorem 4.1’s two-moment Stieltjes ceiling matches exact Eπ[τ1] = 1091.587
to 1091.593 (28.27× tighter than Aldous–Fill’s 30,859) and K(P) = 1089.706 to 1089.788 (28.30×
tighter). (b) Absorbing symmetric birth–death chain (N = 30, heterogeneous killing 0.02 vs. 0.45,
ρ = 0.96105): Theorem 5.1’s two-moment Stieltjes ceiling tracks exact survival within 5%–7% and
tightens ρt by 3.04×.
[6] M. G. Krein and A. A. Nudelman, The Markov Moment Problem and Extremal Problems,
Translations of Mathematical Monographs, vol. 50, American Mathematical Society, Providence,
RI, 1977.
[7] D. A. Levin and Y. Peres, Markov Chains and Mixing Times, 2nd ed., American Mathematical
Society, Providence, RI, 2017.
[8] I. Sason and S. Verd´u, “f-Divergence inequalities,” IEEE Transactions on Information Theory,
vol. 62, no. 11, pp. 5973–6006, 2016.
8
